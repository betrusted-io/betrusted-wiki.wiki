TRNG Online Health Monitors
===========================

- [TRNG Online Health Monitors](#trng-online-health-monitors)
  - [Thinking](#thinking)
    - [Ring Oscillator Implementations](#ring-oscillator-implementations)
    - [Avalanche Generator Implementation](#avalanche-generator-implementation)
  - [Developing](#developing)
    - [Health Tests -- First Iteration](#health-tests----first-iteration)
    - [Testing the Code](#testing-the-code)
  - [Writing Drivers](#writing-drivers)
    - [Testing the On-Line Health Monitors](#testing-the-on-line-health-monitors)
    - ["Works for Me"](#works-for-me)

This post focuses on the implementation of online health monitors for
Precursor/Betrusted's TRNGs. Online health monitors are simple
statistical tests that give users an indication of the quality of the
entropy being produced. On-line health tests are like a tachometer on an
engine: they give an indication of overall health, and can detect when
something fails spectacularly; but they can't tell you if an engine is
designed correctly. Thus, they are complimentary to longer-running,
rigorous diagnostic tests. We cover some of these tests [at our
wiki](<https://github.com/betrusted-io/betrusted-wiki/wiki/TRNG-characterization>),
plus we have a CI bench which generates gigabytes of raw entropy, over
runtimes measured in months, that is run through a series of proofing
tools, such as the Dieharder test suite and the NIST STS test suite.

It's important that the health monitoring happens before any
conditioning or mixing of the raw data happens, and significantly, there
is no one-size-fits-all health monitor for a TRNG: it's even advised by
the ([NIST SP 800-90B sec
4.4](<https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf>))
specification to have tests that are tailored to the noise source.

Thinking
--------

The first thing I do before doing any changes is some book research. As
my graduate advisor, Tom Knight, used to say, "Did you know you could save a
whole afternoon in the library by spending two weeks at the lab bench?"

NIST SP 800-90B section 4.4 specifies some health tests. The NIST spec
seems to be fairly well regarded, so I'll use this as a starting point
for our tests. The tests come with the caveat that they only detect
catastrophic failures in the TRNGs; they are no substitute for a very
detailed, long-run statistical analysis of the TRNG outputs at the
design phase (which we have already done). NIST recommends two tests: a
repetition count test, and an adaptive proportion test.

This is the repetition count test:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/100002010000031A0000012D06C85579A32D87B8.png)

With the following criteria for failure:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000020100000324000002B310A3740636A778EC.png)

And this is the adaptive proportion test:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/10000201000003270000016A88520701DD212B3F.png)

With the following example cutoff values:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/100002010000024800000129FE4C00CA01124835.png)

OK, so now we know the tests. What do these even *mean* in the context
of our TRNGs?

### Ring Oscillator Implementations

Our Ring Oscillator architecture consists of 33 independent ring
oscillators that operate in two phases. In the first phase, the rings
oscillate independently of each other to collect phase noise; the state
of each ring is XOR'd into a state bit through snapshots taken at
regular intervals. In a second phase, they are merged into a single
large ring oscillator, where they then have to reach a consensus. A
single bit is taken from the consensus oscillator, and progressively
shifted into the state of the ring oscillator.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/10000201000005640000039028683430D169D266.png)

Above is a simplified "two bit" version of the generator, where instead
of 33 oscillators we have 3, and instead of 32 bits of entropy we get 2.
The red arrow is the flow of entropy in the first phase, and the green
arrow is the flow of entropy in the second phase. The two phases are
repeated N+1 bit times (33 times in the full implementation, 3 times in
the simplified diagram above).

We can see from the diagram that entropy comes from the following
sources:

-   Random phase accumulated in the smaller ring oscillators due to
    the accumulation of phase noise during a "dwell" phase that can be set by software
    (nominally 1000 ns)
-   Decision noise associated with the sampling jitter of the smaller
    ring oscillators with an initial sampling flip-flop. Note that the
    ring oscillators operate at a higher frequency (~300-500MHz) than
    the sampling rate of the flip flops (100 MHz).
-   Global phase accumulated during the consensus process of the larger
    ring oscillator. The time to achieve consensus is set by a "delay"
    parameter that is set by software (nominally 40ns)
-   Cross-element mixing through the continuous shifting of bits to the
    right, and further XOR'ing of phase

The global phase consensus and cross-element mixing is quite important
because ring oscillators have a tendency to couple and phase-lock due to
crosstalk side-channels on both signal and power. In this architecture,
each ring's local noise conditions, including its crosstalk, is applied
across each of the 32 output bits; and each ring's oscillation is
"reset" with an arbitrary starting value between each cross-element
phase.

A higher rate of aggregate entropy is achieved by running four instances
of the core described above in parallel, and XOR'ing their result
together. In addition, the actual delay/dwell parameters are dynamically
adjusted at run-time by picking some of the generated entropy and adding
it to the base dwell/delay parameters.

Thus, when looking at this architecture and comparing it against the
NIST spec, the question is, how do we apply the Repetition Count test
and the Adaptive Proportion tests? The Repetition Count test is probably
not sensitive enough to apply on the 32-bit aggregate output. It's
probably best to apply the Repetition Count and Adaptive Proportion test
a bit upstream of the final generated number, at the sampled output of
each ring oscillator, just to confirm that no constituent ring
oscillator is "stuck" for any reason. However, the amount of logic
resources consumed by adding this must be considered, since we have (33 * 4) = 132 separate oscillators to consider. Thus, for practical
reasons, it may only be feasible to instrument an output that can be
indicative of the health of one bank of oscillators.

### Avalanche Generator Implementation

The avalanche generator consists of two avalanche diodes biased from a
shared power supply, sampled by a pair of op-amps with a slight bit of
gain; see our page on its [theory of
operation](<https://betrusted.io/avalanche-noise>) for details on the
physics and electronic design. Here, we focus on its system integration.
The outputs of each of the op-amps are sampled with a 12-bit ADC at a
rate of ~1MSPS, and XOR'd together. As this sampling rate is close to
the effective noise bandwidth of the diodes, we reduce the sampling rate
by repeatedly shifting-by-5 and XOR'ing the results a number of times
that can be set by software, nominally, 32 times into a 32-bit holding
register, which forms the final entropy output. This 32x oversampling
reduces the rate of the system to 31.25kHz.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000020100000597000003EABDDF7C0938B2BA18.png)

Thus in this scheme, entropy comes from the following sources:

-   The avalanche properties of two individual diodes. These are
    considered to be high-quality properties derived from the
    amplification of true thermal noise.
-   The sampling interval of the ADC versus the avalanche waveform
-   Noise inherent in the ADC itself
-   Note that the two diodes do share a bias supply, so there is an
    opportunity for some cross-correlation from supply noise, but we
    have not seen this in practice.

Because we are oversampling the avalanche waveform and folding it onto
itself, what we are typically measuring is the projected slope of the
avalanche waveform plus the noise of the ADC. Significantly, the SNR of
the Xilinx 7-series "12-bit" ADC integrated into our FPGA is 60dB. This
means we actually have only 10 "good" bits, implying that the bottom two
bits are typically too noisy to be used for signal measurements. The
XADC primitive compensates for this noise by offering automatic
averaging over 16 samples; we turn this off when sampling the avalanche
noise generators, because we actually *want* this noise, but turn it on
for all the other duties of the XADC.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/100002010000031100000339AB18417294CE44B7.png)

It's also important to consider the nature of sampling this analog
waveform with an ADC. The actual waveform itself can have a DC offset,
or some total amplitude variation, so naturally the LSBs will be dense
in entropy, while the MSBs may be virtually constant. By focusing on the
bottom 5 bits out of 12 with the 5-bit sliding window, we are
effectively ignoring the top 7 bits. What does this do to the effective
waveform? It's a bit easier to show graphically:

Below is a waveform at full resolution.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000020100000234000001704A48F43FBF10CD83.png)

If we were to only consider 11 bits out of the 12, we effectively take
half the graph and "wrap it over itself", as shown below:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000000000000234000000C896CB8CF493E8D873.png)

Down to 10 bits, it looks like this:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/100000000000023200000064F5C695FDC8B240B2.png)

And down to 9 bits, like this:

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000000000000232000000322906A57EFC144E61.png)

And so forth. By the time we are down to just considering 5 bits, we've
now taken the effective DC offset and amplitude variations and turned
them into just another random variable that helps add to the entropy
pool. Now take two of these, XOR them together, and add in the effective
noise of the ADC itself, and you've arrived at the starting point for
the ADC entropy pool.

In terms of on-line entropy tests, it probably makes the most sense to
apply the **Repetition Count test and the Adaptive Proportion tests to
the bottom 5 bits of the raw ADC feed from each avalanche diode** (as
opposed to the full 12-bit output of the ADC). We don't expect to hit
"perfect entropy" with the raw ADC feed, but these tests should be able
to at least isolate situations where e.g. the bias voltage goes too low
and the avalanche effect ceases to work.

In addition to these tests, it's probably good to have an "absolute
excursion" test, where the min/max of the raw avalanche waveforms are
recorded over a time window, to detect a diode that is flatlining or a
bias voltage source that is otherwise malfunctioning. This test is not
suitable for catching if an attacker is maliciously injecting a
deterministic waveform on top of the avalanche diodes, but is
well-suited as a basic health check of the TRNG under nominal
environmental conditions.

Developing
----------

After installing the tooling necessary to build a [Precursor/Betrusted
SoC](https://github.com/betrusted-io/betrusted-wiki/wiki/SoC:-Built-It-From-Scratch),
I started writing the code.

Here's the general method I use to develop code:

1.  Think about what I'm trying to do. See the first section of this
    article.
2.  Write the smaller submodules.
3.  Wrap the smaller modules into a simulation framework that shakes
    most of the skeletons out of the closet.
4.  Repeat 1-3, working your way up the chain until you arrive at your
    full solution.
5.  Write drivers for your new feature
6.  Slot your feature into the actual hardware
7.  Test in real hardware
8.  Continuously integrate, if possible, either by re-running your sim
    against every repo change or better yet recompiling and re-running
    your test on actual hardware.

The key to this loop is the simulation. The better your simulation, the
better your outcome. By "better simulation", I mean, the less
assumptions and approximations made in the test bench. For example, one
could simulate a module by hooking it up to a hand-rolled set of Verilog
vectors that exercises a couple read and write cycles and verifies
nothing explodes; or, one could simulate a module by hooking it up to a
fully simulated CPU, complete with power-on reset and multiple clock
phases, and using a Rust-based framework to exercise the same reads and
writes. The two test benches ostensibly achieve the same outcome, but
the latter checks much more of the hairy corner cases.

For Betrusted/Precursor, we developed a comprehensive simulation
framework that achieves the latter scenario as much as possible. We
simulate a full, gate-level Vex CPU, running a Rust-built BIOS,
employing as many of the Xilinx-provided hardware models as we can for
things like the PLL and global power-on reset. You can make a new
testbench by running the "new_sim.py" script in the
`deps/gateware/sim` directory, and it will automatically copy over all
the basics so you can just instantiate your core module and start
running simulation code.

Another thing I learned perhaps too late was to pick a good IDE. Python
sucks to develop. It sucks even more without an IDE. For a long time I
was writing in vanilla emacs. The game-changer for me was being able to
control-click through modules and find their definitions; most IDEs
support this.

### Health Tests -- First Iteration

From the "thinking" part of the process, I had concerns about the
resource utilization of instrumenting every one of our 133 ring
oscillators with a full set of tests. Thus, one of my early objectives
was to do a feasibility study, where I implement a notional test and
instantiate it across the entire field of oscillators, and then run it
through the compiler to see how many gates it uses.

Just putting the repetition test on all the oscillators consumes about
7% of the FPGA. That's a lot -- by the time I add in the adaptive
proportion test, it would consume as much as a full-fledged
cryptographic accelerator. It also means a lot of power would be burned
as well during operation.

Furthermore, the tests proposed by NIST are pretty effective at
detecting an entropy source whose failure mode is a "flatline" (like an
avalanche generator), but trivially defeated by the nominal failure mode
of a ring oscillator: if the ring oscillator noise source were
substituted with a perfectly deterministic, synchronized square wave, it
would pass both the repetition test and the adaptive proportion test, so
that would be a lot of gates devoted to a set of tests that are expected
to not catch the primary failure mode.

This is where I start to go off-spec. I know, I know -- "never roll your
own" in crypto -- but I think this is a bit different from tinkering
with an algorithm: this is trying to improve a health test. It's less
trying to create your own cipher and more trying to break a known cipher
using techniques that leverage systemic weaknesses (like bits of cipher
state that leak out through side channels) that aren't available as pure
mathematical assumptions.

I won't get rid of the adaptive proportion and repetition test entirely;
even if just for ceremony, leaving some vestige of it in will probably
come in handy some day to help overcome a bureaucrat's fears. Probably
a smarter use of resources is to use the test on the "large ring" only.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/10000201000005640000039028683430D169D266.png)

Recall the architecture of the generator: it consists of 33 small rings
that are run independently, and then selectively merged into one larger
ring. Overall architecture takes a single bit from the larger ring, and
shifts it into the 32 bits of the output entropy pool while XOR'ing
continuously with state coming out of the smaller sub-rings. If we
consider the XOR'ing of the smaller sub-rings to "just be gravy", we
could just examine the output of the larger ring using the two NIST
tests, and still have some confidence against catastrophic failures.
This would reduce the complexity of the test by a factor of 33 while
still being able to make some kind of statement about the health of the
overall state of the machine: even if some of the smaller ring
oscillators somehow got stuck, that's not a problem if the overall ring
could still perform close to expectation.

I'm also going to introduce an extra test that's inspired by the Runs
Test in the STS suite, that I call "MiniRuns". This test records the
frequency of continuous runs of bits: 0/1, 00/11, 000/111, 0000/1111,
etc. This test will offer more insight into the dominant projected
failure mode of the ring oscillator, namely, it oscillating as a
perfectly synchronized square wave. If the oscillator becomes too
deterministic, we should see a shift in the distribution of run lengths.

### Testing the Code

If this were a cooking show, this is the point at which we put the
turkey into an oven, say something to the effect of "...and in about
five hours, your bird should be done..." yet somehow magically pulling
out a finished turkey for carving and presentation.

Fortunately, for this particular element, we already have a pretty good
test bench, located in `deps/gateware/sim/trng_managed`. To better
exercise the health tests, I've redone some of the simulation models to
either inject pre-recorded random values, or use an LFSR to create
pseudo-random values. It's also spiriting to see that the health tests
came in handy in debugging test bench errors, where for example, I had
reversed the polynomial on an LFSR and one of the ring oscillators went
flat, and the health test flagged it should have.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000020100000E3E0000076120FD76E5960AF27C.png)

This test bench is cycle-accurate and instantiates a reduced version of
the Precursor SoC, which includes a RISC-V core running a Rust-based
test program and this particular gateware block. We also pull in a
Xilinx-specific XADC block, so we're able to capture bugs related to
timing and configuration of the XADC itself. Above is an example of what
the test looks like as it's running -- here we see it simulating about 3
milliseconds of virtual time. The big block of green on the lower left
are the various state variables of the health tests updating rapidly
during a power-on self test, and then the more spaced-out updates to the
right are caused by the auto-filling of the TRNG output FIFO.

At this point, a full place-and-route of the system shows that we've
increased the FPGA utilization from 52.55% to 54.70%-- about 2.15% extra
logic for all the health tests. That's a much more palatable end point
than the projected 14% we were going to take instrumenting every single
one of the 132 ring oscillators on the chip!

Writing Drivers
---------------

From the Xous/OS side of things, the changes necessary are fairly
light-fingered. The main thing we need to do is check that we haven't
broken anything by instrumenting the tests, plus add a shell function to
help read out the data and the corresponding hooks in the TRNG server.

Or so I thought!

### Testing the On-Line Health Monitors

This is where reality doesn't meet expectation. After booting up the
system with the drivers in place, the system would hang, on occasion,
for indeterminate lengths of time.

After a bunch more driver-writing and breaking out signals to gain
visibility into the various metrics and failure modes, it turns out that
we had made some bad assumptions about where entropy was coming from. We
were measuring a very poor source of entropy in one of the ring
oscillators, and that was causing the self-tests to fail, which, per
NIST spec, would disallow TRNG operation. And since boot depends on
having random numbers, the boot would fail.

A lot more poking around and testing happened. The bottom line
conclusion is that the "large" ring oscillator is actually low-quality
entropy at the end of the day, and the majority of the entropy is
contributed from the repeated undersampling of the "small" rings. Based
on the shape of the data coming out of the failure modes, I'm guessing
the core problem is that we're oversampling the ring; in other words, it
oscillates probably at around 30MHz, but we're sampling it at 100MHz,
which causes the distribution to be "off". The good news, though, is
that the tests worked, and I now have a test case for exercising the
tests.

The fix to the problem is to take the output of the sampling register
after it's "soaked up" enough entropy from the combination of a small
ring and a large ring.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/1000020100000511000003021CABED3ECE66C37B.png)

As you can see from the above diagram, this is also a perfectly fine
sampling point, because it is the actual output bit of the TRNG as fed
into the downstream system. The logic behind the previous choice of just
looking at the "large" oscillator only was to try and find something
more "raw", under the hypothesis that we would be more likely to catch
problems in the system at a less refined stage; the fallacy is that it
was so "raw" that all we caught was problems.

![](https://raw.githubusercontent.com/wiki/betrusted-io/betrusted-wiki/pictures_monitoring/10000201000002E500000500BB910721BE34CCC0.png)

Above is an example of the `trng` test data output on Precursor, set where
`RO 0` is connected to the "large" oscillator that runs too slowly,
and the others are connected to the final output tap for the test. In
the output, you can see the four ring oscillators (numbered 0-3) with
the frequency of each of five run lengths printed out. `RO 0` has a
significant depression in the count for the run-length 1 bin, compared
to the other oscillators (440 vs 515, 540, and 508).

After wiring up the health tests to the actual output bit of the ring
oscillator TRNG, I saw the system returning to stable boots.

Debugging this problem also forced me to wire up a bunch of other stuff
in the driver, such as interrupt-based error handling, reporting, and an
automated decision mechanism for the MiniRuns test. Since the MiniRuns
test wasn't from the NIST suite, I couldn't simply read a manual to
derive a threshold. Instead, I had to consult with my perlfriend, who
also happens to be an expert at statistics, to help me understand what I
was doing and derive a model that could help me set limits. Originally,
she suggested a chi-square test. This would be great, but the math for
it would be too complicated for an automated quick power-on test. So, we
downgraded the test to simple max/min thresholds on the counts for each
"bin" of runs. I used a similar criteria to that suggested in the NIST
test, that is, alpha = 2^-20, to set the thresholds, and baked that
into the hardware code. Here's a [link to the original
spreadsheet](<https://docs.google.com/spreadsheets/d/1_2r9GkMPnQaNDT1rO6dodm4zKR1j2ADs3-et-QkkGiw/edit?usp=sharing>)
that she used to compute both the chi-square and the final, simpler
min/max tests. One future upgrade could be to implement some recurring
process in Xous that collects updated results from the MiniRuns test and
does the more sophisticated chi-square tests on it; but that's
definitely a "one for the road" feature.

### "Works for Me"

The upshot is that we now have all the mandatory NIST tests plus one
each "tailored" tests for each type of TRNG. Adding the MiniRuns
automated criteria increased utilization to 56%-56.5% -- raising the
total space used by the tests from about 2% of the FPGA to a bit over
4%. The MiniRuns test is expensive because it is currently configured to
check for runs ranging from length 1 to 5 over 4 banks of ring
oscillators -- so that's 5 * 4 * (registers/run ~30?) = ~600
registers just for the core logic, not counting the status readout or
config inputs.

Later on, if I start running out of space, cutting back on some of the
instrumentation or the depth of the runs measured might be a reasonable
thing to do. I would suggest disposing of some of the less effective
NIST tests entirely in favor of the home-grown tests, but in the end I
may have to kick out the more effective supplemental tests. The reality
is that it's much easier to defend keeping inferior-but-spec-compliant
tests in the system, rather than opting for superior tests at the
expense of the specification tests.

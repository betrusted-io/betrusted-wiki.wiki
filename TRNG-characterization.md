# Background
Betrusted contains two TRNGs: a ring oscillator, and an avalanche noise source. The ring oscillator is fully internal to the FPGA, whereas the avalanche noise source is fully external to the FPGA. The ring oscillator is more difficult to disturb by an attacker with physical access to the device, but it is impossible to inspect its construction; the avalanche generator can be visually inspected and verified for correct construction, but likewise can be tampered with by an a attacker with physical access to the hardware.

The final TRNG source as revealed by the cryptographic API servers in Betrusted will combine entropy from both sources by XOR'ing the bitstreams together, hopefully getting the best of both worlds. However, for characterization, we separately and individually characterize raw bitstreams, without whitening, to confirm correct operation of each source individually.

## Data composition
### Avalanche
The avalanche generator consist of two avalanche diodes connected to two channels of a 12-bit ADC. The avalanche generator inherently does not swing rail-to-rail; some headroom is necessary to optimize operation and ensure low power. Thus the ADC values are not directly used as a source of entropy. The 16-bit data result is composed with the following algorithm:

```
            let mut r: u16 = 0;
            for _ in 0..4 {
                r <<= 4;
                wait_adc_sampling_time()
                r ^= noise0() ^ noise1();
            }
```
where `noise0()` and `noise1()` return a 12-bit value that is the ADC code, and `wait_adc_sampling_time()` is just a delay equal to the length of the ADC sampling period. 

In other words, we require that the minimum amplitude of true entropy out of the TRNG be 4 bits, and any entropy present beyond that is just gravy; and a 16-bit result is composed by shifting and overlaying 8 total sets of samples (2 channels by 4 iterations). 

This is necessary in part also because the nature of the avalanche noise generator is to have a set of ramps that go up and down in a somewhat predictable fashion. Some TRNGs resolve this by simply slicing the avalanche noise along a mid-point, and calling all samples above a certain value as 1, and those below as 0. This is effectively decimating the the TRNG down to 1 bit but it has the problem of oversampling: the average "frequency" of the TRNG is quite sensitive to a number of environmental factors, and thus it's hard to pick an appropriate sampling rate. However, the "frequency", as it may be, is "around" 1 MHz when defined as the approximate distance between avalanche peaks. 

XOR'ing the LSB's of two sets of noise diodes should, in theory, create quite a bit of entropy, and at a much higher rate than the zero-crossing methodology. The max bitrate of this RNG is consistent and equal to roughly 1/8th the sample rate of the ADC. In Betrusted, the sample rate of the XADC is 1Msps and thus the peak bitrate of the RNG is about 128kwords per second, and each word is 16 bits in length, so the entropy bitrate is ~2Mbps.

### Ring Oscillator
The ring oscillator architecture consists of several rings of dissimilar speed. There is one slow "sampling" ring, and several faster "noise" rings. The "sampling" ring runs at about 30x-300x the speed of the others.

The idea is to use the slower ring oscillator to clock flip flops that sample the edges of the faster oscillators. Shortly after every low-to-high transition of the slow ring oscillator clock, the noise results are sampled into a fast, stable clock domain, XOR'd together, and shifted into a 32-bit register. Once 32 bits of data are obtained, a flag is set to indicate collection is complete, and the host can read out the data. Thus the bitrate of this RNG is approximately equal to the slow ring oscillator's clock rate (which is entirely variable with temperature and voltage, but targeted to around 1MHz by design). The anecdotal measured entropy bitrate is around 700kbps (64Mbits collected in about 94 seconds).

The slower ring oscillator's routing is forced to run through the length of the FPGA's core fabric, so that it picks up as much jitter noise as possible. The rings are also routed using different strategies, so that local variations are not accidentally cancelled out. Ideally, the magnitude of the jitter picked up by the slower ring is much greater than the period of the fast oscillator. 

As of July 1, 2020, the specific Betrusted RO TRNG consists of a large ring, and four fast rings. The fast rings have lengths of 1, 3, 5, and 7 LUT-inverter stages. Each of the rings "tap" the slow oscillator at different points for sampling: length-1 ring taps at the midpoint, length-3 at 1/4th, length-5 at 1/3, and length-7 at 3/5ths of the way around the slow ring. The sampled fast rings are then synchronized through independent registers (to capture the random variable of each ring vs the stable system clock), and XOR'd together in the system clock domain before being shifted into a 32-bit register for readout.

# Methodology

Two methodologies are used to characterize the TRNGs on Betrusted.

1. Fast sequential readout. 
2. On-demand network readout.

## Fast sequential readout
In this case, data is read out at the maximum rate possible. The idea behind this style of test is to confirm the maximum entropy generation rate. 

The problem is, we do not have a way to store or transfer the gigabytes of entropy necessary to run the Dieharder test suite. Thus, data from the TRNG are read out and stored in an 8MiB chunk of RAM, and downloaded as a serialized file to a host machine. This process is repeated until enough chunks (about 512MiB worth) of data is accumulated to run the Dieharder test suite. 

## On-demand network readout
In this case, data is read out over the network to a host machine, at network speeds. This is fed via a Unix file pipe to Dieharder, allowing the suite to collect the tens of gigabytes of entropy necessary to run its tests without rewinding files. However, the read out is not done at the max possible rate of the TRNG. 

# Results
## Avalanche, fast sequential readout
536MiB of data is collected, sha512 sum of 908aeb1cf060179917913ece75d6fc8bfb4a940d54eb3f25b94a4b27864b5b7f03f3f5139da12cc5c9dffd68d89644869ae703ffa2fe8681bfaf310acde1253e

Run result:
```
$ dieharder -a -g 201 -f av
#=============================================================================#
#            dieharder version 3.31.1 Copyright 2003 Robert G. Brown          #
#=============================================================================#
   rng_name    |           filename             |rands/second|
 file_input_raw|                              av|  5.29e+07  |
#=============================================================================#
        test_name   |ntup| tsamples |psamples|  p-value |Assessment
#=============================================================================#
   diehard_birthdays|   0|       100|     100|0.19117306|  PASSED  
      diehard_operm5|   0|   1000000|     100|0.69956049|  PASSED  
# The file file_input_raw was rewound 1 times
  diehard_rank_32x32|   0|     40000|     100|0.27307619|  PASSED  
# The file file_input_raw was rewound 2 times
    diehard_rank_6x8|   0|    100000|     100|0.21450260|  PASSED  
# The file file_input_raw was rewound 2 times
   diehard_bitstream|   0|   2097152|     100|0.32916713|  PASSED  
# The file file_input_raw was rewound 3 times
        diehard_opso|   0|   2097152|     100|0.73424940|  PASSED  
# The file file_input_raw was rewound 4 times
        diehard_oqso|   0|   2097152|     100|0.81829061|  PASSED  
# The file file_input_raw was rewound 5 times
         diehard_dna|   0|   2097152|     100|0.78622456|  PASSED  
# The file file_input_raw was rewound 5 times
diehard_count_1s_str|   0|    256000|     100|0.93520475|  PASSED  
# The file file_input_raw was rewound 6 times
diehard_count_1s_byt|   0|    256000|     100|0.67804056|  PASSED  
# The file file_input_raw was rewound 6 times
 diehard_parking_lot|   0|     12000|     100|0.99466010|  PASSED  
# The file file_input_raw was rewound 6 times
    diehard_2dsphere|   2|      8000|     100|0.80631826|  PASSED  
# The file file_input_raw was rewound 6 times
    diehard_3dsphere|   3|      4000|     100|0.09414183|  PASSED  
# The file file_input_raw was rewound 7 times
     diehard_squeeze|   0|    100000|     100|0.14023162|  PASSED  
# The file file_input_raw was rewound 7 times
        diehard_sums|   0|       100|     100|0.44092712|  PASSED  
# The file file_input_raw was rewound 7 times
        diehard_runs|   0|    100000|     100|0.19569925|  PASSED  
        diehard_runs|   0|    100000|     100|0.53268667|  PASSED  
# The file file_input_raw was rewound 8 times
       diehard_craps|   0|    200000|     100|0.48571906|  PASSED  
       diehard_craps|   0|    200000|     100|0.09241079|  PASSED  
# The file file_input_raw was rewound 23 times
 marsaglia_tsang_gcd|   0|  10000000|     100|0.00000000|  FAILED  
 marsaglia_tsang_gcd|   0|  10000000|     100|0.53832243|  PASSED  
# The file file_input_raw was rewound 23 times
         sts_monobit|   1|    100000|     100|0.88268876|  PASSED  
# The file file_input_raw was rewound 23 times
            sts_runs|   2|    100000|     100|0.34576702|  PASSED  
# The file file_input_raw was rewound 23 times
          sts_serial|   1|    100000|     100|0.42825544|  PASSED  
          sts_serial|   2|    100000|     100|0.77184155|  PASSED  
          sts_serial|   3|    100000|     100|0.58740561|  PASSED  
          sts_serial|   3|    100000|     100|0.52323279|  PASSED  
          sts_serial|   4|    100000|     100|0.72478868|  PASSED  
          sts_serial|   4|    100000|     100|0.27631546|  PASSED  
          sts_serial|   5|    100000|     100|0.89253074|  PASSED  
          sts_serial|   5|    100000|     100|0.86886473|  PASSED  
          sts_serial|   6|    100000|     100|0.56720125|  PASSED  
          sts_serial|   6|    100000|     100|0.90438202|  PASSED  
          sts_serial|   7|    100000|     100|0.95688259|  PASSED  
          sts_serial|   7|    100000|     100|0.69049177|  PASSED  
          sts_serial|   8|    100000|     100|0.86978377|  PASSED  
          sts_serial|   8|    100000|     100|0.14078118|  PASSED  
          sts_serial|   9|    100000|     100|0.47499599|  PASSED  
          sts_serial|   9|    100000|     100|0.37985735|  PASSED  
          sts_serial|  10|    100000|     100|0.80097054|  PASSED  
          sts_serial|  10|    100000|     100|0.93202904|  PASSED  
          sts_serial|  11|    100000|     100|0.63533866|  PASSED  
          sts_serial|  11|    100000|     100|0.72659443|  PASSED  
          sts_serial|  12|    100000|     100|0.97705430|  PASSED  
          sts_serial|  12|    100000|     100|0.68587652|  PASSED  
          sts_serial|  13|    100000|     100|0.67529970|  PASSED  
          sts_serial|  13|    100000|     100|0.67419362|  PASSED  
          sts_serial|  14|    100000|     100|0.79636938|  PASSED  
          sts_serial|  14|    100000|     100|0.43053706|  PASSED  
          sts_serial|  15|    100000|     100|0.47951104|  PASSED  
          sts_serial|  15|    100000|     100|0.76244768|  PASSED  
          sts_serial|  16|    100000|     100|0.68758955|  PASSED  
          sts_serial|  16|    100000|     100|0.73312096|  PASSED  
# The file file_input_raw was rewound 23 times
         rgb_bitdist|   1|    100000|     100|0.69495547|  PASSED  
# The file file_input_raw was rewound 23 times
         rgb_bitdist|   2|    100000|     100|0.88475605|  PASSED  
# The file file_input_raw was rewound 24 times
         rgb_bitdist|   3|    100000|     100|0.33465628|  PASSED  
# The file file_input_raw was rewound 24 times
         rgb_bitdist|   4|    100000|     100|0.19630558|  PASSED  
# The file file_input_raw was rewound 25 times
         rgb_bitdist|   5|    100000|     100|0.76707206|  PASSED  
# The file file_input_raw was rewound 26 times
         rgb_bitdist|   6|    100000|     100|0.39077590|  PASSED  
# The file file_input_raw was rewound 27 times
         rgb_bitdist|   7|    100000|     100|0.45212688|  PASSED  
# The file file_input_raw was rewound 28 times
         rgb_bitdist|   8|    100000|     100|0.25343935|  PASSED  
# The file file_input_raw was rewound 29 times
         rgb_bitdist|   9|    100000|     100|0.98595371|  PASSED  
# The file file_input_raw was rewound 31 times
         rgb_bitdist|  10|    100000|     100|0.71066887|  PASSED  
# The file file_input_raw was rewound 32 times
         rgb_bitdist|  11|    100000|     100|0.71593718|  PASSED  
# The file file_input_raw was rewound 34 times
         rgb_bitdist|  12|    100000|     100|0.87456330|  PASSED  
# The file file_input_raw was rewound 34 times
rgb_minimum_distance|   2|     10000|    1000|0.67883197|  PASSED  
# The file file_input_raw was rewound 34 times
rgb_minimum_distance|   3|     10000|    1000|0.83820278|  PASSED  
# The file file_input_raw was rewound 35 times
rgb_minimum_distance|   4|     10000|    1000|0.37211677|  PASSED  
# The file file_input_raw was rewound 35 times
rgb_minimum_distance|   5|     10000|    1000|0.17950497|  PASSED  
# The file file_input_raw was rewound 35 times
    rgb_permutations|   2|    100000|     100|0.77863942|  PASSED  
# The file file_input_raw was rewound 35 times
    rgb_permutations|   3|    100000|     100|0.93853168|  PASSED  
# The file file_input_raw was rewound 36 times
    rgb_permutations|   4|    100000|     100|0.02931757|  PASSED  
# The file file_input_raw was rewound 36 times
    rgb_permutations|   5|    100000|     100|0.41512889|  PASSED  
# The file file_input_raw was rewound 37 times
      rgb_lagged_sum|   0|   1000000|     100|0.71392037|  PASSED  
# The file file_input_raw was rewound 38 times
      rgb_lagged_sum|   1|   1000000|     100|0.53595464|  PASSED  
# The file file_input_raw was rewound 40 times
      rgb_lagged_sum|   2|   1000000|     100|0.43651016|  PASSED  
# The file file_input_raw was rewound 43 times
      rgb_lagged_sum|   3|   1000000|     100|0.58673998|  PASSED  
# The file file_input_raw was rewound 47 times
      rgb_lagged_sum|   4|   1000000|     100|0.68351386|  PASSED  
# The file file_input_raw was rewound 51 times
      rgb_lagged_sum|   5|   1000000|     100|0.35046231|  PASSED  
# The file file_input_raw was rewound 56 times
      rgb_lagged_sum|   6|   1000000|     100|0.33356155|  PASSED  
# The file file_input_raw was rewound 62 times
      rgb_lagged_sum|   7|   1000000|     100|0.47537982|  PASSED  
# The file file_input_raw was rewound 68 times
      rgb_lagged_sum|   8|   1000000|     100|0.17976396|  PASSED  
# The file file_input_raw was rewound 75 times
      rgb_lagged_sum|   9|   1000000|     100|0.25710617|  PASSED  
# The file file_input_raw was rewound 83 times
      rgb_lagged_sum|  10|   1000000|     100|0.32334979|  PASSED  
# The file file_input_raw was rewound 92 times
      rgb_lagged_sum|  11|   1000000|     100|0.86609124|  PASSED  
# The file file_input_raw was rewound 101 times
      rgb_lagged_sum|  12|   1000000|     100|0.12230157|  PASSED  
# The file file_input_raw was rewound 111 times
      rgb_lagged_sum|  13|   1000000|     100|0.25379869|  PASSED  
# The file file_input_raw was rewound 121 times
      rgb_lagged_sum|  14|   1000000|     100|0.24604802|  PASSED  
# The file file_input_raw was rewound 133 times
      rgb_lagged_sum|  15|   1000000|     100|0.05549815|  PASSED  
# The file file_input_raw was rewound 145 times
      rgb_lagged_sum|  16|   1000000|     100|0.99483303|  PASSED  
# The file file_input_raw was rewound 158 times
      rgb_lagged_sum|  17|   1000000|     100|0.90674354|  PASSED  
# The file file_input_raw was rewound 171 times
      rgb_lagged_sum|  18|   1000000|     100|0.77928826|  PASSED  
# The file file_input_raw was rewound 185 times
      rgb_lagged_sum|  19|   1000000|     100|0.76670368|  PASSED  
# The file file_input_raw was rewound 200 times
      rgb_lagged_sum|  20|   1000000|     100|0.13847406|  PASSED  
# The file file_input_raw was rewound 216 times
      rgb_lagged_sum|  21|   1000000|     100|0.80486018|  PASSED  
# The file file_input_raw was rewound 232 times
      rgb_lagged_sum|  22|   1000000|     100|0.69022280|  PASSED  
# The file file_input_raw was rewound 250 times
      rgb_lagged_sum|  23|   1000000|     100|0.10946179|  PASSED  
# The file file_input_raw was rewound 267 times
      rgb_lagged_sum|  24|   1000000|     100|0.47255874|  PASSED  
# The file file_input_raw was rewound 286 times
      rgb_lagged_sum|  25|   1000000|     100|0.16189798|  PASSED  
# The file file_input_raw was rewound 305 times
      rgb_lagged_sum|  26|   1000000|     100|0.66220913|  PASSED  
# The file file_input_raw was rewound 325 times
      rgb_lagged_sum|  27|   1000000|     100|0.99652553|   WEAK   
# The file file_input_raw was rewound 346 times
      rgb_lagged_sum|  28|   1000000|     100|0.78998409|  PASSED  
# The file file_input_raw was rewound 367 times
      rgb_lagged_sum|  29|   1000000|     100|0.12229688|  PASSED  
# The file file_input_raw was rewound 389 times
      rgb_lagged_sum|  30|   1000000|     100|0.21416911|  PASSED  
# The file file_input_raw was rewound 412 times
      rgb_lagged_sum|  31|   1000000|     100|0.00006609|   WEAK   
# The file file_input_raw was rewound 435 times
      rgb_lagged_sum|  32|   1000000|     100|0.19601983|  PASSED  
# The file file_input_raw was rewound 435 times
     rgb_kstest_test|   0|     10000|    1000|0.99276658|  PASSED  
# The file file_input_raw was rewound 436 times
     dab_bytedistrib|   0|  51200000|       1|0.46249697|  PASSED  
# The file file_input_raw was rewound 437 times
             dab_dct| 256|     50000|       1|0.34034616|  PASSED  
Preparing to run test 207.  ntuple = 0
# The file file_input_raw was rewound 437 times
        dab_filltree|  32|  15000000|       1|0.02751019|  PASSED  
        dab_filltree|  32|  15000000|       1|0.58225411|  PASSED  
Preparing to run test 208.  ntuple = 0
# The file file_input_raw was rewound 438 times
       dab_filltree2|   0|   5000000|       1|0.33964020|  PASSED  
       dab_filltree2|   1|   5000000|       1|0.48677072|  PASSED  
Preparing to run test 209.  ntuple = 0
# The file file_input_raw was rewound 438 times
        dab_monobit2|  12|  65000000|       1|0.84221453|  PASSED  
```
Note that some failures/weak results are expected due to the fact that the file was "rewound" several times during certain tests.

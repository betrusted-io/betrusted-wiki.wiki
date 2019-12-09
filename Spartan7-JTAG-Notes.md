## Notes on JTAG capture for analysis
Connect MDO4104B-6 logic analyzer to TCK, TDI, TDO, TMS. 

Vivado hardware manager continuously spams the JTAG bus, so we need a trigger code.

Abuse the "SPI" decode module to do a serial decode of TDI to create a reliable-enough trigger code. JTAG isn't SPI, but if you connect TMS to the "SS" of SPI, TDI to "MOSI" of SPI, and TCK to "SCLK" of SPI, the initial high pulse to traverse to the IR instruction state creates a nice "SS" framing of all but one bit of the IR code.

So, configure the socpe as follows:
* TMS -> SPI SS
* TDI -> SPI MOSI
* Word size: 7 bits
* Bit order: LSB first

To test this works, we can trigger off of XADC while running the HW dashboard function. Here's how we translate the XADC IR code into a SPI packet:

```
XADC code example. XADC IR code is 110111. It is shifted LSB first.
cycle    a b | c d e f g h i | j
TMS    0 1 1 | 0 0 0 0 0 0 0 | 1 X X
TDI    0 0 0 | 0 0 1 1 1 0 1 | 1 X X

cycle key:
a - select-DR-scan
b - select-IR-scan
c - capture-IR - begin "SPI" packet
d - shift-IR
e - LSB of IR
i - end "SPI" packet
j - MSB of IR, TMS goes high. MSB is "lost" because of concurrent TMS high.
```

The resulting XADC code then seen by the oscope is (as LSB first, cycles c-i): 101_1100 -> 0x5C trigger code

More worked examples:

eFuse FUSE_KEY code example. FUSE_KEY IR code is 110001.
```
TMS 0 1 1 | 0 0 0 0 0 0 0 | 1 X X
TDI 0 0 0 | 0 0 1 0 0 0 1 | 1 X X
rewrite as LSB first: 100_0100 -> 0x44 trigger code
```

eFuse FUSE_USER code example. FUSE_USER IR code is 110011.
```
TMS 0 1 1 | 0 0 0 0 0 0 0 | 1 X X
TDI 0 0 0 | 0 0 1 1 0 0 1 | 1 X X
rewrite as LSB first: 100_1100 -> 0x4C trigger code
```

eFuse FUSE_CNTL code example. FUSE_CNTL IR code is 110100.
```
TMS 0 1 1 | 0 0 0 0 0 0 0 | 1 X X
TDI 0 0 0 | 0 0 0 0 1 0 1 | 1 X X
rewrite as LSB first: 101_0000 -> 0x50 trigger code
```
### Facilitating post-capture processing
Define a "parallel bus", which has "clocked data" selected under "define inputs". Map bits [2:0] as {TDI, TMS, TDO}. 

Now "event table" will only display clocked events instead of all samples. Event table can be exported as a CSV for later protocol post-processing.

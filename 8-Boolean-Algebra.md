## OCR AS and A Level Computer Science - unofficial errata et corrigenda

Reminder for tags to use:
* `CERROR` - confirmed error
* `LERROR` - unconfirmed error
* `TERROR` - unconfirmed trivial error
* `DEBATE` - debateable issue
* `EXTRA` - information beyond GCE A level
* `TTYPO` - trivial typos
* `OERRATA` - from the official errata

### Section 8 - Boolean Algebra

### Boolean Algebra - Adders and D-type Flip-Flops

#### D-type flip-flops (page 239)

`DEBATE` `kjw`: Claim that D-types are always positive edge triggered - is this true?

#### The use of a D type flip flop as a memory unit (page 240)

`LERROR` `kjw`: In the example and question the D signal is _changing often as the clock rises_ which will give an unpredcitable Q output for rising edge triggered D type. The D signal must be setup and be stable when the clock rises. The diagrams might benefit from some analogue reality with slew rates and noise depending on what the authors want to convey. On a trivial note, there is some inconsistency in hypenation of flip-flop.

## OCR AS and A Level Computer Science - unofficial errata et corrigenda

Reminder for tags to use:
* `CERROR` - confirmed error
* `LERROR` - unconfirmed error
* `TERROR` - unconfirmed trivial error
* `DEBATE` - debateable issue
* `EXTRA` - information beyond GCE A level
* `TTYPO` - trivial typos
* `OERRATA` - from the official errata

### Section 4 - Exchanging Data

### Introduction to SQL - Exchanging Data

#### Example 1 (page 96)

`DEBATE` `kjw`: There is a lot of use of dates which are delimited by `#` (hash) sign. This may not be standard SQL, perhaps this is MS Access only? (TODO - check this).

### Introduction to SQL - Defining and Updating Tables Using SQL

#### Example 2 (page 103)

`LERROR` `kjw`: A table is created with a type of `CourseID CHARACTER(6)NOT NULL` - based on standard SQL (I think!) and types listed on page 101 this should be `CourseID CHAR(6) NOT NULL`.

#### The SQL INSERT INTO statement (page 103)

`LERROR` `kjw`: The INSERT statements for `Employee` tables repeatedly use `"1125"` (i.e. double quotes type this as compatible with a VARCHAR) for `EmpID` which is defined as an `INTEGER`.


### Boolean Algebra - Adders and D-type Flip-Flops

#### D-type flip-flops (page 239)

`DEBATE` `kjw`: Claim that D-types are always positive edge triggered - is this true?

#### The use of a D type flip flop as a memory unit (page 240)

`LERROR` `kjw`: In the example and question the D signal is _changing often as the clock rises_ which will give an unpredcitable Q output for rising edge triggered D type. The D signal must be setup and be stable when the clock rises. The diagrams might benefit from some analogue reality with slew rates and noise depending on what the authors want to convey. On a trivial note, there is some inconsistency in hypenation of flip-flop.

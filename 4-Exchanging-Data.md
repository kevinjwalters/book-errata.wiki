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

#### Asymmetric (public key) encryption (page 79)

`DEBTATE` `kjw`: The previous section mentions the challenges of key distribution with symmetric shared keys and implies that asymmetric offers a solution to this. There's nothing in the asymmetric section which explains how the public key is distributed other than starting it is `made public`. The diagram shows distribution of the public key with an orange, curved, dotted line but does not explain how a man in the middle attack would be dealt with.

#### Example 1 (page 96)

`DEBATE` `kjw`: There is a lot of use of dates which are delimited by `#` (hash) sign. This may not be standard SQL, perhaps this is MS Access only? (TODO - check this).

### Introduction to SQL - Defining and Updating Tables Using SQL

#### Example 2 (page 103)

`LERROR` `kjw`: A table is created with a type of `CourseID CHARACTER(6)NOT NULL` - based on standard SQL (I think!) and types listed on page 101 this should be `CourseID CHAR(6) NOT NULL`.

#### The SQL INSERT INTO statement (page 103)

`LERROR` `kjw`: The INSERT statements for `Employee` tables repeatedly use `"1125"` (i.e. double quotes type this as compatible with a VARCHAR) for `EmpID` which is defined as an `INTEGER`.

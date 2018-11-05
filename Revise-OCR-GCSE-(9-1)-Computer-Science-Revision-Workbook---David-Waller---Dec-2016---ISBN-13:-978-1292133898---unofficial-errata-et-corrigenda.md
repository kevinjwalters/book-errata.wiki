## Unofficial errata et corrigenda

`Revise OCR GCSE (9 1) Computer Science Revision Workbook`

`David Waller`

`Dec-2016`

`ISBN-13: 978 1292133898`


### Fetch-decode-execute cycle 2 (page 4)

#### Q2

The same fundamental error persists throughout the question and
answers, the assembler language instructions are reading and writing memory
so the MAR/MDR after FDX on the implied Von Neumann architecture (ignoring
pipelining because it's GCSE and question states "at end" of FDX) will hold
the data address and data value not the instruction address and instruction
data value. This mean Table 1 MAR should be 3 and MDR should be 9. Table 2
MAR/MDR should be 4 and 3. Table 3 MAR/MDR should be 5 and 12.

### RAM and ROM (page 7)

#### Q4

The answer says, "One from: Sets of instructions needed for the
computer to start. Data used by a program when it is executing" but the
question is about data stored in RAM. The "Sets of instructions needed for
the computer to start." is a classic GCSE answer for a use of ROM, not RAM
as pointed out in Q3 answer.

## Unofficial errata et corrigenda

`Revise OCR GCSE (9 1) Computer Science Revision Workbook`

`David Waller`

`Dec-2016`

`ISBN-13: 978 1292133898`

Contact: enquiries@pearson.com.

Reminder for tags to use:
* `CERROR` - confirmed error
* `LERROR` - unconfirmed error
* `DEBATE` - debateable issue
* `EXTRA` - information beyond GCSE level

### Fetch-decode-execute cycle 2 (page 4)

#### Q2

`CERROR` `kjw`: The same fundamental error persists throughout the question and
answers, the assembler language instructions are reading and writing memory
so the MAR/MDR after FDX on the implied [Von Neumann architecture](https://en.wikipedia.org/wiki/Von_Neumann_architecture) (ignoring
[pipelining](https://en.wikipedia.org/wiki/Pipeline_(computing)) because it's GCSE and question states "at end" of [FDX](https://en.wikipedia.org/wiki/Instruction_cycle)) will hold
the data address and data value not the instruction address and instruction
data value. This means Table 1 MAR should be 3 and MDR should be 9. Table 2
MAR/MDR should be 4 and 3. Table 3 MAR/MDR should be 5 and 12.

If the question had used instructions with values (immediate addressing) with implied (from contiguous instruction addresses) storage of value within the opcode then the answer would have been correct. GCSE examples sometimes use assembler syntax like `LOAD #3` to represent these. The lack of a standard syntax makes these questions difficult to answer.

##### Publisher's response

> Page 4
>
> Table 1 should be:
>
> Address | Contents
> ------------ | -------------
> Program Counter | 1
> MAR | 3
> MDR | 9
> Accumulator | 9
>
> Answers to page 4
>
> Table 2 (a) should be:
>
> Address | Contents
> ------------ | -------------
> Program Counter | 2
> MAR | 4
> MDR | 3
> Accumulator | 12
> 
> Table 3 (b) should be:
>
> Address | Contents
> ------------ | -------------
> Program Counter | 3
> MAR | 5
> MDR | 12
> Accumulator | 12


### RAM and ROM (page 7)

#### Q4

`CERROR` `kjw`: The answer says, "One from: Sets of instructions needed for the
computer to start. Data used by a program when it is executing" but the
question is about data stored in RAM. The "Sets of instructions needed for
the computer to start." is a classic GCSE answer for a use of ROM, not RAM
as pointed out in Q3 answer.

Question mentions "State one example of data which is stored in RAM" which could be intererpreted as any value stored in RAM or limited to answers which only refer to data, i.e. no instructions.

##### Publisher's response

> Please change to:
> 
> One from: Stores program instructions that the computer is processing. Stores data that the computer is using as it executes the program. 


### Ethical and legal issues (page 31)

`LERROR` `Owen`: The answer for 1(b) includes "It has been estimated that about 50% of jobs in the film industry have been lost by the copying and sharing of videos. Peer-to-peer sharing therefore creates unemployment." This could be a misinterpretation of [BBC dot.life blog: How damaging is illegal file-sharing?](http://www.bbc.co.uk/blogs/technology/2009/05/how_damaging_is_illegal_filesh.html) which references "a report produced by consultants called Europe Economics, which was commissioned by one of the creative bodies". The key issue here is the BBC article says threatened, _not lost_:

> It says up to 800,000 jobs in the creative industries, out of 1.8 million in total, are threatened.

_TODO - REPORT._

### Transmission Media (page 15)

`DEBATE` `kjw`: Answer comparing fibre to copper states, "Advantage: Signals are transmitted over longer distances and at faster speeds." This is true if faster speeds refers to bandwidth but unfortunately not true for latency/propagation speed.

`EXTRA` Signal propagation is a bit complicated for GCSE but even single-mode fibre (using typical refractive index medium) appears to be _very slightly_ slower:
* https://networkengineering.stackexchange.com/questions/16438/speed-of-light-in-copper-vs-fiber-why-is-fiber-better
* https://physics.stackexchange.com/questions/80043/how-fast-does-light-travel-through-a-fibre-optic-cable
The question isn't about this but the lowest latency link would be microwave or similar with direct line of sight through air.

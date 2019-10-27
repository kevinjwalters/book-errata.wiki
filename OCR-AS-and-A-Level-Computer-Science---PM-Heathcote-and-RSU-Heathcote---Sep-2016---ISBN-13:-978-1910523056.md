## Unofficial errata et corrigenda

`OCR AS and A Level Computer Science`

`PM Heathcote and RSU Heathcote`

`Sep-2016`

`ISBN-13: 978-1910523056`

Contact: support@pgonline.co.uk (word doc is preferred format)

Official Errata: https://www.pgonline.co.uk/library/documents/ocr_h446_textbook_errata.pdf (all of these appear to be applied to the January 2019 reprint)

Reminder for tags to use:
* `CERROR` - confirmed error
* `LERROR` - unconfirmed error
* `TERROR` - unconfirmed trivial error
* `DEBATE` - debateable issue
* `EXTRA` - information beyond GCE A level
* `TTYPO` - trivial typos
* `OERRATA` - from the official errata

### Sections

* [[1 Components of a Computer]]
* [[2 Systems Software]]
* [[3 Software Development]]
* [[4 Exchanging Data]]
* [[5 Networks and Web Technologies]]
* [[6 Data Types]]
* [[7 Data Structures]]
* [[8 Boolean Algebra]]
* [[9 Legal, Moral, Ethical and Cultural Issues]]
* [[10 Computational Thinking]]
* [[11 Programming Techniques]]
* [[12 Algorithms]]

### Components of a Computer - Processor Components - Exercise (page 6)

`DEBATE` `kjw`: Question 2.i says `Memory unit` - this has _not_ been defined, emphasis on use of `unit`. Control unit has been defined.

### Components of a Computer - Processor Performance

#### Words and word size - Address bus (page 8)

`DEBATE` `kjw`: This may just be a simplification but the addresses can be at word / bus width resolution, e.g. a 32bit wide data and address bus could address 16GiB if memory operations were limited to word-aligned writes/reads.

#### Exercises (page 9)

`EXTRA` `kjw`: Q2 the previous text combined with the code suggests this is an unusual machine with fixed size  instructions, a 16bit data bus, 8bit registers and an 8bit address bus. The Pentium is mentioned on the previous page and while its murky 8086 ancestry with _segment_ feature may not be covered by A level it is still capable of that [ancient segment technique](https://en.wikipedia.org/wiki/X86_memory_segmentation) used to extend 16bit to 20bit addressing. And the Pentium Pro introduced [Physical Address Extension (PAE)](https://en.wikipedia.org/wiki/Physical_Address_Extension) to give a larger virtual address space.

### Components of a Computer - Types of Processor

#### Reduced Instruction Set Computers (RISC) (page 12)

`TTYPO` `kjw`: comma missing from `STO` instruction.

`LERROR` `kjw`: `However, because each instructions [sic] takes the same amount of time, i.e. one clock cycle` - most people would interpret `takes` as the duration of execution from start to finish, not just the ability to issue the instruction. A load from memory (`LDA` in the cited code) is highly unlikely to guarantee to complete within a single clock cycle. Also, plural typo `instructions`.

`DEBATE` `kjw`: `RISC has largely replaced CISC as a processor design` - I would agree with this but an astute reader would query the current Intel x86 chips (P6) which have the appearance of CISC but with a more complicated story under the covers.

#### Co-processor systems (page 13)

`DEBATE` `kjw`: `It may be used to perform floating point arithmetic` - given use of present tense this looks like an error. The days of the 80387 and the 68881 are long gone, the more current ARM Cortex-M0 design doesn't have an FP co-pro.

#### Multi-core and parallel systems (page 13)

`DEBATE` `kjw`: Would be intersting to know the (authoritative) source for IBM Blue Gene having `4,098` processors. Blue Gene racks appears to have 1024 processors and used a 3D interconnect which does not require all dimensions to be the same. 4096 is a power is 2^12. The other two could be spares or for interfacing or scheduling or a typo??


### Components of a Computer - Input Devices

#### Digital Cameras (page 18)

`LERROR` `kjw`: The `Bayer colour filter` figure shows a filter which is reflecting certain wavelengths of (perpendicular) light at strange angles. This is far from a simple abosrption filter. It suggests it's either dichroic or diffractive, the latter is more likely based on the angles. I'd like to know whose design of sensor this is as it looks like an incorrect diagram. The approaches using diffraction appear to be more about dispersing the incident multi-spectrial light to different sensors rather than any sort of reflecting to a light dump - see https://www.cinema5d.com/the-future-of-image-sensor-technology-beyond-the-bayer-cfa/ 


### Components of a Computer - Output Devices

#### Screens - LCD monitors (page 20)

`LERROR` `kjw`: It says `Liquid Crystal display (LCD) monitors contains groups of red, green, blue diodes to form each pixel`. This looks wrong probably due to confusion/typo with diodes from the **D** in LE**D** or maybe the transistors which are part of the TFT? They cannot be diodes because a _requirement_ for LCD is to alternate the voltage across the electrodes. Also, the advantage list would also be better if the fourth item said `LEDs for back-lighting` rather than just `LEDs` to avoid any confusion. 

#### Laser Printers (page 21)

`DEBATE` `kjw`: `which are 1200 dpi makes photorealistic prints impossible and best left to inkjet printers` strongly suggest dpi is responsible for lack problematic reproduction of photographs. Given that 300dpi dye sublimation printers did a good job, this is more likely to be due to the lack of mixing/diffusion of the CMYK toner dots on a laser and hence its failure to produce the required continuous colour range needed for photographs.

### Components of a Computer - Storage Devices

#### Hard disk (page 25)

`EXTRA` `kjw`: Perhaps not part of syllabus, but it's a shame not to mention that the head movement is the slow part of the hard disk giving rise to interest in (average) seek time metrics. This is also a large part of the basis for preventing or removing fragmentation. Defragmentation on page 40 mentions `magnetic hard disk` but does not explicity address why it would be used there and why it would be pointless (and reduce lifetime) on an SSD.

### Components of a Computer - Storage Devices

#### Virtual Storage (page 28)

`DEBATE` `kjw`: `the operating system may copy the Word software and data to hard disk to free up RAM` - this is very unlikely for a modern o/s. The Word software (in terms of its code/text segment) would not have changed and it would be discarded from RAM and simply read back from the original disk location avoiding the superfluous write. Perhaps this is a simplification?

### Systems Software - Functions of an Operating System

#### What is an operating System? (page 30)

`DEBATE` `kjw`: uses the term `loader` - `boot loader` would be more specific and avoid confusion with [loader](https://en.wikipedia.org/wiki/Loader_(computing)) that loads executables and libraries into memory.

`TERROR` `kjw`: Two arrows are missing from the page table figure. The contrast/colour difference could be greater between the two groups of memory.

#### Virtual memory (page 31)

`DEBATE` `kjw`: `jobs` term is introduced without defining it. Process is used a few paragraphs before, why not stick with process? Is this a reference to IBM JCL style jobs? In Unix, jobs are a shell feature, the term used by at/batch/cron systems and more casually by a few other systems like printing. Windows introduced a job object in NT 5.0.

#### Processor scheduling (page 32)

`LERROR` `kjw`: Referring to the scheduler, `Of course, this is a much more complex task on a large multi-user network where many users may, for example, be accessing the same database or running different applications` - this doesn't make sense. The scheduler only runs on each computer and is indepedent from other schedulers regardless of whether they are connected to a network or not. Are there any (process-level) distributed schedulers in a non-research environment?

#### Backing store management (page 34)

`DEBATE` `kjw`: `Backing store` isn't really defined here. Most readers would know that files and applications are ultimately stored on some form of non-volatile (secondary) storage like disk or SSD but now backing store is introduced.

### Systems Software - Types of operating system

#### Distributed operating system (page 35)

`LERROR` `kjw`: The is over-selling the capabilities of a `distributed operating system`. Do any operating systems come with features that will distribute an arbitrary job across a number of hosts? The sentence `Intranets, for example, may use a distributed system, in which the system is configured as a cluster of servers that share memory and tasks, providing more power than a single server resulting in better performance`. The most common clustered configurations have virtual IPs that can be migrated and they share disks in a crude, exclusive manner (perhaps VMS was less crude). What cluster software or o/s offers memory sharing across the network? There are middleware solutions close to this like offerings from GigaSpaces but these do not get used for basic Intranets.

#### Operating systems used by mobile phones (page 36)

`LERROR` `kjw`: Regarding the o/s for the radio side of things in smartphones: `These low-level system have a range of security vulernabilities permitting others to gain control over a mobile device` - that's an incredibly broad statement to be made in the present tense. I suspect this is a reference to the Broadcom Wi-Fi exploit (https://www.wired.com/story/broadpwn-wi-fi-vulnerability-ios-android/) from 2017 but maybe not if this book was written in 2016? Even if it's not, it's wrong to suggest that a small real-time o/s will always have vulnerbilities.

#### BIOS (Basic Input Output System) (page 38)

`LERROR` `kjw`: `BIOS is the program stored in EPROM (Erasable Programmable Read-Only Memory)` - EPROMS are the ones that need UV light to erase them, this is a relic from a brief period in the 80s (https://www.arlabs.com/bios_history.html).

### Systems Software - The Nature of Applications

#### Open source vs close source (page 42)

`LERROR` `kjw`: The fourth point about `Open Source software` is wrong, it states, `Any new software created from Open Source software must also be "open"` - there's confusion here over the subset of licenses which include a clause on copyleft (https://opensource.org/faq#copyleft).

`LERROR` `kjw`: When referring to open source, `There isn't a commercial organisation behind the software` - this is not universally true. Some software houses release some/all of their products as open source and sell support and training, some may offer basic versions as open source and advanced features are commercial (e.g. MySQL), others may bundle software in some way (e.g. RedHat).


### Systems Software - Programming Language Translations

#### Assembler (page 44)

`LERROR` `kjw`: It says, `Before an assembly code program can be executed, it must be translated into the equivalent machine code, or an intermediate form called bytecode` - this is wrong, as it's already pointed out (with the unmentioned exception of macros, instruction set version compatibility and optimal choice of instruction) there is typically a 1:1 correspondence between assembler and machine code instructions. The term `bytecode` is usually used as an intermediate form for one of more high level languages or a specific compiler. Examples: UCSD p-code, Java bytecode (also generated by other languages, e.g. Jython), MSFT Common Intermediate Language (CIL). Also covered on https://stackoverflow.com/questions/1782415/what-is-the-difference-between-assembly-code-and-bytecode

#### Linkers and loaders (page 49)

`LERROR` `kjw`: `Is is the job of the linker to put the appropriate machine addresses in all the external call and return instructions` - `call` makes sense, `return` does not as this as an instruction would not use an address even for the non-classical link register approach.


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

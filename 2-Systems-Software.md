## OCR AS and A Level Computer Science - unofficial errata et corrigenda

Reminder for tags to use:
* `CERROR` - confirmed error
* `LERROR` - unconfirmed error
* `TERROR` - unconfirmed trivial error
* `DEBATE` - debateable issue
* `EXTRA` - information beyond GCE A level
* `TTYPO` - trivial typos
* `OERRATA` - from the official errata

### Section 2 - Systems Software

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

`LERROR` `kjw`: `BIOS is the program stored in EPROM (Erasable Programmable Read-Only Memory)` - EPROMS are the ones that need UV light to erase them, this is a relic from a brief period in the 80s (https://www.arlabs.com/bios_history.html) and these are highly unlikely to be found in any PC in use.

### Systems Software - The Nature of Applications

#### Open source vs close source (page 42)

`LERROR` `kjw`: The fourth point about `Open Source software` is wrong, it states, `Any new software created from Open Source software must also be "open"` - there's confusion here over the subset of licenses which include a clause on copyleft (https://opensource.org/faq#copyleft).

`LERROR` `kjw`: When referring to open source, `There isn't a commercial organisation behind the software` - this is not universally true. Some software houses release some/all of their products as open source and sell support and training, some may offer basic versions as open source and advanced features are commercial (e.g. MySQL), others may bundle software in some way (e.g. RedHat).


### Programming Language Translations

#### Assembler (page 44)

`LERROR` `kjw`: It says, `Before an assembly code program can be executed, it must be translated into the equivalent machine code, or an intermediate form called bytecode` - this is wrong, as it's already pointed out (with the unmentioned exception of macros, instruction set version compatibility and optimal choice of instruction) there is typically a 1:1 correspondence between assembler and machine code instructions. The term `bytecode` is usually used as an intermediate form for one of more high level languages or a specific compiler. Examples: UCSD p-code, Java bytecode (also generated by other languages, e.g. Jython), MSFT Common Intermediate Language (CIL). Also covered on https://stackoverflow.com/questions/1782415/what-is-the-difference-between-assembly-code-and-bytecode

#### Stages of compilation (page 47)

`LERROR` `kjw`: The second stage is referred to as just `syntax analysis` whereas on the next page the section title is `Syntax analysis and semantic analysis` - the latter look correct. It may also help to call second stage `syntax analysis and semantic analysis (parsing)` as parsing term is frequently used.

#### Accessing the symbol table (page 48)

`DEBATE` `kjw`: Is it common to refer to hash collisions in the context of a hash table as synonyms? This seems confusing. The term is also used on page 204 which explains hash tables. https://algs4.cs.princeton.edu/34hash/ and https://www.cs.cornell.edu/courses/cs3110/2014fa/lectures/13/lec13.html do not use this term. Perhaps the mechanism of how hash tables work is also better left for page 204.

#### Linkers and loaders (page 49)

`LERROR` `kjw`: `Is is the job of the linker to put the appropriate machine addresses in all the external call and return instructions` - `call` makes sense, `return` does not as this as an instruction would not use an address even for the non-classical link register approach.

`DEBATE` `kjw`: `A relocating loader can load the object code anywhere in memory, provided the programmer has used no absolute addresses and the object code is in relocatable format`. This is confusing for A level, the case of a programmer in a high or mid-level language setting a pointer to a particular address in memory is exceptionally rare for application programming and in many cases would be strange/poor programming practise. And for referring to memory-apped hardware, relocation isn't relevant.

Is is the job of the linker to put the appropriate machine addresses in all the external call and return instructions` - `call` makes sense, `return` does not as this as an instruction would not use an address even for the non-classical link register approach.

#### Advantages of library routines

`LERROR` `kjw`: It's misleading to state libraries are `error-free` particularly given the audience of the book.

# Text Rectangles, Text Utilities, And Reports

* Charles Wetherell
* 23 December 2021
* Version 2
* Text rectangle; Strings; Text; String utility
* Programming languages; documentation; software engineering
* Data structures; Literate programming; Software design; Software specification
* Libraries; Packages

## Introduction

The *text rectangle* is a data type I first learned about from a long forgotten article in a programming magazine from the 1980's. This was back in the days when building utilities for a time-shared, text-based, TTY-console driven OS was quite the rage; Unix and C were just beginning to take over the world. Since then, I have used text rectangles in many formal and informal projects and have reimplemented them repeatedly on various systems. My flavor may not be the original anymore but is nutritious software nonetheless.

I believe Emacs provides a similar facility, but I have never been able to make it work.

**Bonus Reader Challenge:** Find the original paper which may not use the term "text rectangle".

Informally, a text rectangle is a (possibly empty) vector of character strings. The strings (aka *texts*) need not all be the same length and may themselves be empty. There is no particular content requirement on the strings themselves except that they need to have a method which will return their *byte length* and their *character count*. The strings also need a *catenation operation* which will return a new string. The distinction between byte length and character count is necessary to manage character sets which are not necessarily one byte per character. The intention is that characters are aligned vertically when they appear at the same character index in separate lines.

So an example text rectangle looks like this:

    abC•
    12345zy•
    A lazy dog•
    •
    And a smarty cat•
    ran away with a silver sp00n•
    12/12/12•

For the example, each line is marked with a visible • character to show its end. The text rectangle would manage this on its own with special marks. Notice that the fourth line is the empty string.

As a general rule, *functional characters* like *tab* and *carriage return* are not a good idea in the strings. The strings, however, cannot just be underlying language string items because the text rectangles themselves want to unaware of whether the strings are terminated or length managed. To be more specific, even in a C implementation, the strings should be allowed to have embedded *null characters* (the C locution `0x0` character or `\0`).

## Text Rectangle Operations

Text rectangles only have a handful of basic operations. The strings inside are also called *lines*. Depending on what seems sensible, they can be indexed from zero or from one.

* **Creation:** Presumably a text rectangle can be created empty but it makes sense for the creation to allow one or more strings to start.

* **Height:** The number of lines in a text rectangle.

* **Width:** The length of the longest line in text rectangle. There are two flavors of width: bytes and characters. For simplicity, assume that the appropriate flavor is used automatically. A complete specification must be more careful.

* **Vertical catenation (Below):** Two text rectangles can be combined, one above the other, to create a new text rectangle whose lines are the lines of the first rectangle above the lines of the second. As with all operations, the implementation may allow data sharing, but this is not visible to the client and so the strings inside the new text rectangles are distinct from the strings in the inputs.

* **Pad:** Create a new text rectangle from an existing one by padding each line of the input to the width of the original text rectangle using a supplied padding character. A possible second form is given a padding string that is repeated to provide the padding with the last repeat possibly truncated on a particular line as necessary to fit the width.

* **Horizontal catenation (Paste):** Each of a text rectangle's lines is padded and then the matching line from a right text rectangle operand is concatenated to provide a line for the output text rectangle. There are two special cases. If the right rectangle is taller than the left, the left rectangle is padded below with empty lines and those lines are padded normally before the line concatenations. If the right rectangle is shorter than the left, the remaining lines from the left text rectangle are simply copied below the lines created with the help of the right rectangle — no padding to them is done. As usual, the input text rectangles are unchanged by the operation.

* **Project:** Take a range specification *[m, n]* and return lines *m* through *n* of the text rectangle as a vector of strings. There are obviously more details about the nature of *m* and *n*.

* **Slice:** Take a range specification *[m, n]* and return a text rectangle which contains the string slices from character *m* to character *n* of each line of its input text rectangle. Again, there are details about the use of *m* and *n*.

This is enough to provide a simple algebra of text rectangles and enough to design a precise definition. 

It is important to notice what is not specified:

* No input/output for text rectangles.
* No automatic padding anywhere which gives rise the to *ragged right* nature of the text rectangles.
* No internal manipulation of the character strings (that is, of the lines).
* Any allocation or garbage collection is invisible as is every aspect of the text rectangle's inner structure.

All of these *stringy* operations are left to the text rectangle client. That is intentional so that the type is kept simple.

For convenience, the text rectangle type might want to define a secondary string vector type to make it easier for the client to manipulate inputs and outputs. Depending on the implementation, the type might also provide *factories* for storage management both of text rectangles and of strings.

## String Utilities

String utilities can be built on top of text rectangles. A common utility I have built over and over is format a vector of numbers into a text rectangle with decimal points correctly aligned. Another is to create a column header or divider line (like in a spreadsheet) from a string and use it to build a titling text rectangle. By keeping the string utilities separate from the text rectangles, each is more versatile and each is simpler.

Text rectangles provide human visible data more or less in the style of a spreadsheet or the traditional columns of an account book. I have even used them to construct data arrays where were then to be included in source code for other programs.

## Reports

Reports use text rectangles and string utilities to generate standardized reporting blocks. They may also include methods to show the reports on output devices, files, and logs (many systems include logging which is separate from the standard I/O operations). Of necessity, reports are somewhat more idiosyncratic and tailored to the particular situation. It is not entirely clear that there is a useful and standard definition even for report building blocks. For example, reports I have built often include specifics about the underlying system so that the report can be identified clearly in the future. Nonetheless, I think it is appropriate to try to experiment with a common report framework. Maybe it is still possible to abstract the components of a report away from the details of implementation on specific systems.

## Examples

The Ruby Golf game implementation I wrote (see other research proposals) uses text rectangles, string utilities, and reports as a replacement for a dashboard while the program runs. The particular implementation of these tools is not very sophisticated. Here is an example of a progress report:

    +======================================+
    | Fri Dec 17 11:19:10 2021; Elapsed: 0 |
    | Welcome to Golf                      |
    +======================================+

This is an example of a typical data report. Notice the nested use of the *box utility*. Also notice that sizes are automatically adjusted as necessary.

    Game start.
    +=================================================================================+
    | Fri Dec 17 11:19:10 2021; Elapsed: 0                                            |
    | Serial = 1; ID = 70077370524220; processed = false; hash = 86339482; parent = 0 |
    | +=============================================================+                 |
    | | Col Col Col Col Col Col Col                                 |                 |
    | | --- --- --- --- --- --- ---                                 |                 |
    | | CT  D5  HK  CJ  SQ  C9  S8                                  |                 |
    | | CQ  S3  D2  D8  S4  DA  CA                                  |                 |
    | | H6  ST  HJ  CK  D4  C3  D9                                  |                 |
    | | D3  C5  C6  H5  DT  SA  H4                                  |                 |
    | | S9  C2  DJ  D6  C7  HT  S2                                  |                 |
    | |                                                             |                 |
    | | Stock:  S6 DQ DK S5 SK S7 HA H3 H9 D7 C4 H7 H2 HQ C8 H8 SJ  |                 |
    | | Played:                                                     |                 |
    | +=============================================================+                 |
    +=================================================================================+

Finally, here is a typical program execution/debugging report.

    Step 100; |Hash| = 182; |WL| = 93
    +===================================================================================+
    | Fri Dec 17 11:19:10 2021; Elapsed: 0                                              |
    | Serial = 193; ID = 70077370669200; processed = true; hash = 25881961; parent = 66 |
    | +====================================================+                            |
    | | Col Col Col Col Col Col Col                        |                            |
    | | --- --- --- --- --- --- ---                        |                            |
    | | CT  D5  HK  CJ  SQ  C9  S8                         |                            |
    | | CQ  S3  D2  D8  S4  DA  CA                         |                            |
    | | H6  ST  HJ  CK  D4      D9                         |                            |
    | | D3  C5  C6  H5  DT      H4                         |                            |
    | |     C2      D6  C7                                 |                            |
    | |                                                    |                            |
    | | Stock:  S5 SK S7 HA H3 H9 D7 C4 H7 H2 HQ C8 H8 SJ  |                            |
    | | Played: C3 S2 SA DK S9 HT DJ DQ S6                 |                            |
    | +====================================================+                            |
    +===================================================================================+

## The Project

This project is not quite research — it is more an exercise in software engineering. The components might be

* Absolutely tight specifications for text rectangles and string utilities.
* Good specifications for reports.
* A reference implementation in one language.
* Derivative implementations in other languages.
* A mechanism to (publicly) share the results.
* An evaluation report on the project.

I also plan to use the text rectangle project for

* Comparative evaluation of programming languages and techniques.
* Tutorial/educational writing about practical programming.
* Investigation into documentation tools — particularly literate programming.
* Programming style guidelines and techniques.

Personally, I want to do this project fairly early on (at least for the specification and one reference implementation) because it is a useful building block for other projects. I think it would be a better project with collaborators because of the group effect: more eyes mean better results.



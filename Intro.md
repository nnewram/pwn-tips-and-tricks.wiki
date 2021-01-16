# Pwn Tips and Tricks, a short guide
As I have experienced first hand the lack of information on pwn online.\
I thought I'd help the community by creating a short wiki on the dirtiest tips and tricks that I know,\
if I am missing something, which I surely am, please feel free to add it!\
\
In this handbook several topics will be covered, the goal is to put as much information as possible\
in a dense collection that is easy to come back to.

## General Topics
* [Arbitrary Write](wiki/general/arbitrary-write)
* [Arbitrary Read](wiki/general/arbitrary-read)
* [Limited Write](wiki/general/limited-write)
* [Limited Read](wiki/general/limited-read)

## Bypassing Protections
* [PIE](wiki/protections/bypassing-PIE)
* [ASLR](wiki/protections/bypassing-ASLR)
* [RELRO](wiki/protections/bypassing-RELRO)
* [canary](wiki/protections/bypassing-canary)
* [seccomp](wiki/protections/bypassing-seccomp)
* [Combinations](wiki/protections/bypassing-multiple-protections)

## Heap Topics
* [Good Sources](https://github.com/shellphish/how2heap)
* [Leaking Libc](wiki/heap/leaking-libc)
* [Use After Free](wiki/heap/uaf)
* [Double Free](wiki/heap/double-free)
* [Exploiting malloc](wiki/heap/exploiting-malloc)

## Format String
* [General format string exploit](wiki/format-string/format-string-exploit)
* [32 Bit](wiki/format-string/32bit)
* [64 Bit](wiki/format-string/64bit)

## Finishing an exploit
* [Executable Stack](wiki/endgame/execstack)
* [ROP](wiki/endgame/return-oriented-programming)
* [GOT](wiki/endgame/global-offset-table)
* [One Shot Gadgets](wiki/endgame/the-holy-grail)

## Misc
* [the Fall of mmap](wiki/misc/abusing-mmap)
* [Predicting Randomness](wiki/misc/predicting-random)
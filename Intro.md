# Pwn Tips and Tricks, a short guide
As I have experienced first hand the lack of information on pwn online.\
I thought I'd help the community by creating a short wiki on the dirtiest tips and tricks that I know,\
if I am missing something, which I surely am, please feel free to add it!\
\
In this handbook several topics will be covered, the goal is to put as much information as possible\
in a dense collection that is easy to come back to.

## General Topics
* [Arbitrary Write](/general/arbitrary-write)
* [Arbitrary Read](/general/arbitrary-read)
* [Limited Write](/general/limited-write)
* [Limited Read](/general/limited-read)

## Bypassing Protections
* [PIE](/protections/bypassing-PIE)
* [ASLR](/protections/bypassing-ASLR)
* [RELRO](/protections/bypassing-RELRO)
* [canary](/protections/bypassing-canary)
* [seccomp](/protections/bypassing-seccomp)
* [Combinations](/protections/bypassing-multiple-protections)

## Heap Topics
* [Good Sources](https://github.com/shellphish/how2heap)
* [Leaking Libc](/heap/leaking-libc)
* [Use After Free](/heap/uaf)
* [Double Free](/heap/double-free)
* [Exploiting malloc](/heap/exploiting-malloc)

## Format String
* [General format string exploit](/format-string/format-string-exploit)
* [32 Bit](/format-string/32bit)
* [64 Bit](/format-string/64bit)

## Finishing an exploit
* [Executable Stack](/endgame/execstack)
* [ROP](/endgame/return-oriented-programming)
* [GOT](/endgame/global-offset-table)
* [One Shot Gadgets](/endgame/the-holy-grail)

## Misc
* [the Fall of mmap](/misc/abusing-mmap)
* [Predicting Randomness](/misc/predicting-random)
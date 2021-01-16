# Pwn Tips and Tricks, a short guide
As I have experienced first hand the lack of information on pwn online.\
I thought I'd help the community by creating a short wiki on the dirtiest tips and tricks that I know,\
if I am missing something, which I surely am, please feel free to add it!\
\
In this handbook several topics will be covered, the goal is to put as much information as possible\
in a dense collection that is easy to come back to.

## General Topics
* [Arbitrary Write](https://github.com/nnewram/pwn-tips-and-tricks/wiki/general/arbitrary-write.md)
* [Arbitrary Read](https://github.com/nnewram/pwn-tips-and-tricks/wiki/general/arbitrary-read.md)
* [Limited Write](https://github.com/nnewram/pwn-tips-and-tricks/wiki/general/limited-write.md)
* [Limited Read](https://github.com/nnewram/pwn-tips-and-tricks/wiki/general/limited-read.md)

## Bypassing Protections
* [PIE](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-PIE)
* [ASLR](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-ASLR)
* [RELRO](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-RELRO)
* [canary](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-canary)
* [seccomp](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-seccomp)
* [Combinations](https://github.com/nnewram/pwn-tips-and-tricks/wiki/protections/bypassing-multiple-protections)

## Heap Topics
* [Good Sources](https://github.com/shellphish/how2heap)
* [Leaking Libc](https://github.com/nnewram/pwn-tips-and-tricks/wiki/heap/leaking-libc)
* [Use After Free](https://github.com/nnewram/pwn-tips-and-tricks/wiki/heap/uaf)
* [Double Free](https://github.com/nnewram/pwn-tips-and-tricks/wiki/heap/double-free)
* [Exploiting malloc](https://github.com/nnewram/pwn-tips-and-tricks/wiki/heap/exploiting-malloc)

## Format String
* [General format string exploit](https://github.com/nnewram/pwn-tips-and-tricks/wiki/format-string/format-string-exploit)
* [32 Bit](https://github.com/nnewram/pwn-tips-and-tricks/wiki/format-string/32bit)
* [64 Bit](https://github.com/nnewram/pwn-tips-and-tricks/wiki/format-string/64bit)

## Finishing an exploit
* [Executable Stack](https://github.com/nnewram/pwn-tips-and-tricks/wiki/endgame/execstack)
* [ROP](https://github.com/nnewram/pwn-tips-and-tricks/wiki/endgame/return-oriented-programming)
* [GOT](https://github.com/nnewram/pwn-tips-and-tricks/wiki/endgame/global-offset-table)
* [One Shot Gadgets](https://github.com/nnewram/pwn-tips-and-tricks/wiki/endgame/the-holy-grail)

## Misc
* [the Fall of mmap](https://github.com/nnewram/pwn-tips-and-tricks/wiki/misc/abusing-mmap)
* [Predicting Randomness](https://github.com/nnewram/pwn-tips-and-tricks/wiki/misc/predicting-random)
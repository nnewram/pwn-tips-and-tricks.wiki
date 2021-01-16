# Arbitrary Write
The arbitrary write implies two things
* It is possible to write anywhere
* It is possible to write anything

If these two conditions are met, we are almost at the endgame of our exploit. \
Abusing an arbitrary write can be simple but it can also be the hardest thing to do.

## Using arbitrary write with partial or arbitrary read
If it is the case that we already have an arbitrary read, \
we can simply use a [One Shot Gadget](/endgame/the-holy-grail) and we have shell. \
If for some reason this does not work, or is non trivial; there are other techniques.

### Arbitrary write in libc
If we can write arbitrarily in libc, we can target a few things, see [One Shot Gadget](/endgame/tho-holy-grail). \
The following variables are the easiest to target
* __free_hook
* __malloc_hook
* __realloc_hook
* __memalign_hook

Not as commonly known, there are also a couple of other places we can target.

* __libc_message
* pthread_exit
* clone
* fork

And many more, for all targetable functions see [Shell Finder](https://github.com/nnewram/shellFinder)

### Arbitrary write in linker
Assuming the use of ld-linker, there are targetable points in the exit of a program. \
namely in _dl_fini. In _dl_fini, there are relative calls and jumps which can be used for rce. \
The easiest one to target is the call do _rtld_global+3976 (might vary) where the arguments are \
_rtld_local+2440. This occurs around line 120 in the disassembly.

### Arbitrary write in binary
If we instead have arbitrary write in the binary, \
see the constraints, [RELRO](/protections/bypassing-RELRO) \
and how to exploit, [GOT](/endgame/global-offset-table)

### Arbitrary write in stack
This variation is slightly more complex as it is almost never a general case, the stack is a messy place. \
Generally we want to overwrite some return address further up on the stack such that when we later return, \
we will return to what we wrote. \
However, if we only can write to the stack, as in, we do not know any other segments, there is one trick that does the job. \
Consider the following case:
* We have arbitrary write in stack
* We don't know any other segment
* We can only write once

This might seem like game over, but rather, we can actually use this. If we know where a return address is \
we can overwrite the last byte/bytes of that address in order to with some percentage chance hit the goal address. \
see [limited write](/general/limited-write) for more information.

## Arbitrary write without any read
This can seem impossible at first glance, but there is always a pwn in sight! \
However, there are a couple of scenarios where it is fully possible to leverage.

### Leveraging relative write
If we somehow can write relative to some address, \
we can use the partial write [limited write](/general/limited-write) techniques.

### Last resort
When in doubt, and especially on 32 bit! You can always try guesstemating where the segments will be, \
brute force is not recommended but if there is no other way, it might just work and can be worth considering.


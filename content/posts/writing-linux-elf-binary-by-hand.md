---
title: "Writing a Linux ELF Binary by Hand"
date: 2026-11-29
tags:
  - linux
  - programming
description: "Building a small Linux executable by hand, one byte at a time, and what each part of the file does."
draft: false
---

I came across [_this YouTube video_](https://youtu.be/JM9jX2aqkog), and it made
me want to know what actually happens when I type `./main` and a program runs,
down to the bytes sitting in the file. So I tried it myself: built a Linux
executable by hand, one byte at a time, and got the kernel to run it. This post
is what I learned along the way.

Before we get to ELF, we need to be clear on what a file is on Linux,
and how anything knows what is inside one. That is where we will start. If you
already know this, you can skip straight to [_ELF_](#what-is-an-elf-binary).

## What is a file on Linux?

A file is a named collection of data stored somewhere on a storage device, like
`hello.txt` or `photo.png`.

```bash
$ printf "Hi" > hello.txt
$ xxd hello.txt
00000000: 4869                                     Hi
```

We made a file called `hello.txt` and wrote `Hi` into it. `48 69` is just those
two characters written in hex (the ASCII codes for `H` and `i`).

So a file holds data, the data is bytes, the filesystem decides how those bytes
are stored and retrieved, and the filename is how we point at them. To Linux
itself, `.jpg`, `.pdf`, `.txt` and `.mp3` files are all the same kind of thing:
regular files full of bytes.

If every file is just bytes, how does anything know that one of them is an image
and another one is code?

## File formats

A _file format_ is an agreement about how the bytes inside a file are arranged and
what they mean. It answers one question: how should a program read these bytes?

A PNG reader knows where to find the header, the image dimensions, the color
information, the compression scheme and the pixel data. A PDF reader knows about
objects, pages and fonts. Neither one can make sense of the other's bytes, because
they were written to different agreements.

## The `file` command

`file` tells us what a file actually is by looking at what is inside it.

```bash
$ file hello.txt
hello.txt: ASCII text, with no line terminators

$ file wallpaper.png
wallpaper.png: PNG image data, 2873 x 1389, 8-bit/color RGB, non-interlaced
```

It did not go by the extension; it opened the file and looked at the contents.

There are three things it uses, roughly in this order.

**Filesystem tests.** First it checks whether the path is a special filesystem
object at all, like a directory, a socket or a device, rather than a regular file.

**Magic numbers.** Most binary formats begin with a fixed sequence of bytes that
identifies them. These are called _magic numbers_, or _magic bytes_.

| Format | First bytes               |
| ------ | ------------------------- |
| PNG    | `89 50 4E 47 0D 0A 1A 0A` |
| JPEG   | `FF D8 FF`                |
| PDF    | `25 50 44 46`             |
| ZIP    | `50 4B 03 04`             |
| ELF    | `7F 45 4C 46`             |

We can check that last one ourselves. Here is a Rust program that does not do
anything interesting:

```rust
fn main() {
    println!("Hello World");
}
```

Compile it:

```bash
$ rustc main.rs
```

And look at the start of the binary it produced:

```bash
$ xxd main | head -n 1
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
```

There they are, `7f 45 4c 46`. The last three bytes are `E`, `L` and `F` in ASCII,
so an ELF file is easy to spot by eye in a hex dump.

The first byte, `0x7f`, is the ASCII `DEL` control character. It is not printable,
so ordinary text almost never starts with it. If the magic number were just `ELF`,
a text file that happened to begin with the word "ELF" would be mistaken for a
binary. Starting with a non-printable byte rules that out:

```bash
$ printf 'ELF is a format\n' > elf.txt
$ file elf.txt
elf.txt: ASCII text
```

Other formats use the same trick. PNG starts with `0x89`, a byte outside the ASCII
range, followed by `PNG` and then `0D 0A 1A 0A` (`\r\n`, `Ctrl-Z`, `\n`). Those
extra bytes also catch files that were corrupted by tools that convert line
endings or strip the high bit.

**Text patterns.** Plenty of formats have no magic number at all. Source code is
just text. For those, `file` falls back on looking for familiar patterns in the
text itself:

```bash
$ file main.rs
main.rs: C source, ASCII text
```

So it knows the file is text, but it does not work out that the text is Rust.
Rust's syntax looks a lot like C's: braces, semicolons, `main()`, function calls.
`file` does not know about Rust, so it matches the closest pattern it has, which is
C. The extension plays no part in this. Rename the file and the answer is the same:

```bash
$ cp main.rs main.txt
$ file main.txt
main.txt: C source, ASCII text
```

One more thing worth trying:

```bash
$ printf "Hi" > hello.txt
$ file hello.txt
hello.txt: ASCII text, with no line terminators

$ mv hello.txt hello.png
$ file hello.png
hello.png: ASCII text, with no line terminators
```

`file` still reports `hello.png` as ASCII text and not an image, because the
contents never changed, only the filename did. The extension is only a hint, for
humans and for programs that choose to trust it.

It works the other way too. If we write just the first 16 bytes an ELF file
starts with, and nothing else, `file` is convinced:

```bash
$ printf '\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00' > fake_elf
$ file fake_elf
fake_elf: ELF 64-bit LSB (SYSV)
```

It even reports details: 64-bit, LSB, SYSV. Those come from the bytes after the
magic number, which we will look at later. But the kernel is not fooled:

```bash
$ chmod +x fake_elf
$ ./fake_elf
exec format error: ./fake_elf
```

`file` only looks at the first few bytes. To actually run a program, the kernel
needs much more than that, and the rest of this post is about what that is.

## What is an ELF binary?

Now that we know what a file is, let's look at ELF. By the end of this post we
will have written our own binary byte by byte, by hand, without any compiler,
linker or `libc`.

ELF stands for **E**xecutable and **L**inkable **F**ormat. It is the format Linux
and most other Unix-like systems use for compiled code, and not just for finished
programs but for everything the toolchain passes around on the way to one.

It comes in three kinds.

**Relocatable files** (`.o`) are what the compiler produces from a single source
file. The code inside is not pinned to any particular address yet, which is what
"relocatable" means. The linker takes several of these and combines them into
something that can actually run.

**Executable files** are finished programs. The addresses are settled, and the
file describes how the kernel should lay it out in memory when `exec` starts it.

**Shared object files** (`.so`) are used both when building and when running a
program. The linker can link against one at build time, and the dynamic linker can
load one into a process at startup. That is how a program gets `libc` without
carrying its own copy.

The ELF we will write is an executable, and it will print `Hello, World!` when
run. Everything we need about the format comes from the
[_ELF specification_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.intro.html),
but we will only cover the parts our program uses.

## How a normal hello world gets built

Before writing our own, let's look at how a hello world program in C is built.

```c
// main.c

#include <stdio.h>

int main(void) {
    puts("Hello, World!");
    return 0;
}
```

```bash
$ gcc -c main.c -o main.o
$ gcc main.o -o hello
$ ./hello
Hello, World!
```

We have a source file called `main.c`. When we run `gcc -c main.c -o main.o`,
it creates the _relocatable object_ `main.o`, which the linker can combine with
other object files to resolve addresses.

In the source code we use a function called `puts` to print `"Hello, World!"` to
stdout, but we never define it ourselves. This function comes from `libc`, which
is a dynamically linkable shared object file.

```bash
$ readelf -s main.o

Symbol table '.symtab' contains 6 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS main.c
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    1 .text
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    5 .rodata
     4: 0000000000000000    30 FUNC    GLOBAL DEFAULT    1 main
     5: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND puts
```

> All the `Value` entries are 0 because `main.o` is a relocatable object file, not an executable.
> Its final memory addresses haven't been decided yet.

When we inspect the symbol table of `main.o`, `puts` is marked `UND` (undefined):
`main.o` uses it, but doesn't say where it comes from. When we create the binary using
`gcc main.o -o hello`, it dynamically links `libc` and generates the executable.
We can verify the dynamically linked `libc` with:

```bash
$ readelf -d hello

Dynamic section at offset 0x2dc8 contains 27 entries:
 Tag                Type                 Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000c (INIT)               0x1000
 ...more
```

> `-d` displays the contents of the file's dynamic section, if it has one.

Our handmade binary will skip all of this. No `libc`, no `puts`, no linker. It
will make system calls to the kernel directly.

## Segments and sections

An ELF file has two different ways of describing its contents:

1. **Segments** describe how to load the program into memory.
2. **Sections** describe how the file is logically organized (code, data, symbols,
   debug info and so on).

|                      | Segments                | Sections                        |
| -------------------- | ----------------------- | ------------------------------- |
| Purpose              | Loading and running     | Linking, debugging, inspection  |
| Used by              | The kernel's ELF loader | Linker, debugger, ELF utilities |
| Required to execute? | Yes                     | No                              |
| Example              | `PT_LOAD`, `PT_INTERP`  | `.text`, `.data`, `.bss`        |

Each one has its own list in the file:

- The **program header table** is a list of segments. Each entry tells the kernel
  "take these bytes from the file and put them at this address in memory".
- The **section header table** is a list of sections, used by tools like the
  linker, `gdb` and `readelf`.

The kernel only reads segments to run a program, so our binary will have **no
sections at all**. That keeps it small.

> **NOTE**: Everything here is for 64-bit x86 (x86-64) Linux.

## The plan

Our file will have four parts, one after another:

```text
offset   size   what
0x00     64     ELF header
0x40     56     program header (one segment)
0x78     14     "Hello, World!\n"
0x86     37     machine code
------   ---
total    171 bytes
```

We will ask the kernel to load the file at address `0x400000`, so anything at file offset
`X` ends up at memory address `0x400000 + X`. The string will be at `0x400078`
and the code will start at `0x400086`.

One more thing before we write bytes: x86-64 is _little-endian_. Numbers that
take more than one byte are stored lowest byte first. So the 2-byte number
`0x0002` is written as `02 00`, and the 8-byte address `0x400086` is written as
`86 00 40 00 00 00 00 00`. Every number below follows this rule.

## Step 1: The ELF header (64 bytes)

The ELF header is always at the very start of the file. It says what kind of file
this is, what CPU it is for, where the program starts, and where to find the
program and section header tables.

### `e_ident` (16 bytes) {#e_ident}

The first 16 bytes tell any program reading the file how to read everything that
follows.

| Byte    | Name            | Our value     | Meaning                                  |
| ------- | --------------- | ------------- | ---------------------------------------- |
| 0 to 3  | Magic number    | `7f 45 4c 46` | `DEL`, `E`, `L`, `F`                     |
| 4       | `EI_CLASS`      | `02`          | 64-bit (`01` would be 32-bit)            |
| 5       | `EI_DATA`       | `01`          | Little-endian (`02` would be big-endian) |
| 6       | `EI_VERSION`    | `01`          | ELF version, always 1                    |
| 7       | `EI_OSABI`      | `00`          | Target OS or ABI, see below              |
| 8       | `EI_ABIVERSION` | `00`          | Version of that ABI, 0 when unused       |
| 9 to 15 | Padding         | `00`          | Unused, always zero                      |

`EI_OSABI` lets a file say it uses features specific to one operating system.
We use none, so we write `0`. That is also what normal Linux binaries use.

| Value  | Meaning                                                                                  |
| ------ | ---------------------------------------------------------------------------------------- |
| `0x00` | No OS-specific extensions (what we use)                                                  |
| `0x03` | Linux / GNU                                                                              |
| Other  | [_See the spec_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.eheader.html#osabi) |

```text
7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
```

### `e_type` (2 bytes) {#e_type}

What kind of ELF file this is.

| Value | Meaning                                                                            |
| ----- | ---------------------------------------------------------------------------------- |
| `1`   | Relocatable file (`.o`)                                                            |
| `2`   | Executable file                                                                    |
| `3`   | Shared object file (`.so`)                                                         |
| Other | [_See the spec_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.eheader.html) |

We are writing an executable, so `2`.

```text
02 00
```

### `e_machine` (2 bytes) {#e_machine}

Which CPU the code is for.

| Value  | Meaning                                                                                      |
| ------ | -------------------------------------------------------------------------------------------- |
| `0x3e` | x86-64                                                                                       |
| Other  | [_See the spec_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.eheader.html#e_machine) |

```text
3e 00
```

### `e_version` (4 bytes) {#e_version}

ELF version again. Always `1`.

```text
01 00 00 00
```

### `e_entry` (8 bytes) {#e_entry}

The memory address of the first instruction to run. Once the kernel has loaded
the program, it jumps here.

Our code starts at file offset `0x86` (64 bytes of ELF header + 56 bytes of
program header + 14 bytes of string = 134 = `0x86`). The file is loaded at
`0x400000`, which is the address the GNU linker traditionally uses for
executables, so the _entry point_ is `0x400086`.

```text
86 00 40 00 00 00 00 00
```

### `e_phoff` (8 bytes) {#e_phoff}

Where the program header table starts in the file. Ours comes right after the
64-byte ELF header, so `0x40`.

```text
40 00 00 00 00 00 00 00
```

### `e_shoff` (8 bytes) {#e_shoff}

Where the section header table starts in the file. We have none, so `0`.

```text
00 00 00 00 00 00 00 00
```

### `e_flags` (4 bytes) {#e_flags}

CPU-specific flags. x86-64 doesn't define any, so `0`.

```text
00 00 00 00
```

### `e_ehsize` (2 bytes) {#e_ehsize}

Size of this ELF header: 64 bytes = `0x40`.

```text
40 00
```

### `e_phentsize` and `e_phnum` (2 bytes each) {#e_phentsize}

Size of one program header (56 bytes = `0x38`), and how many there are (`1`).
Together with `e_phoff`, these tell the kernel exactly where the program
header table is and how big it is.

```text
38 00
01 00
```

### `e_shentsize`, `e_shnum` and `e_shstrndx` (2 bytes each) {#e_shentsize}

The same information for the section header table: size of one entry, how many
there are, and which section holds the section names. We have no sections, so
all three are `0`.

```text
00 00
00 00
00 00
```

### The whole ELF header

```text
7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00   e_ident
02 00                                             e_type      executable
3e 00                                             e_machine   x86-64
01 00 00 00                                       e_version   1
86 00 40 00 00 00 00 00                           e_entry     0x400086
40 00 00 00 00 00 00 00                           e_phoff     64
00 00 00 00 00 00 00 00                           e_shoff     0
00 00 00 00                                       e_flags     0
40 00                                             e_ehsize    64
38 00                                             e_phentsize 56
01 00                                             e_phnum     1
00 00                                             e_shentsize 0
00 00                                             e_shnum     0
00 00                                             e_shstrndx  0
```

## Step 2: The program header (56 bytes)

A program header describes one segment. It tells the kernel: take this many bytes
from this place in the file, put them at this address in memory, and give them
these permissions.

We need just one segment, covering our string and our code.

### `p_type` (4 bytes) {#p_type}

What kind of segment this is.

| Value | Meaning                                                                                   |
| ----- | ----------------------------------------------------------------------------------------- |
| `0`   | Unused entry, ignored                                                                     |
| `1`   | `PT_LOAD`: load into memory                                                               |
| Other | [_See the spec_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch5.pheader.html#p_type) |

We want our bytes loaded into memory, so `PT_LOAD`.

```text
01 00 00 00
```

### `p_flags` (4 bytes) {#p_flags}

Memory permissions for the segment. Each permission is one bit, and we add up the
ones we want.

| Value | Permission |
| ----- | ---------- |
| `1`   | Execute    |
| `2`   | Write      |
| `4`   | Read       |

The program needs to read the string and execute the code. Nothing changes after
loading, so we don't need write. Read + Execute = 4 + 1 = `5`.

```text
05 00 00 00
```

### `p_offset` (8 bytes) {#p_offset}

Where the segment's bytes start in the file. Right after the ELF header and the
program header: 64 + 56 = 120 = `0x78`.

```text
78 00 00 00 00 00 00 00
```

### `p_vaddr` (8 bytes) {#p_vaddr}

The memory address where those bytes should end up: `0x400000 + 0x78 = 0x400078`.

```text
78 00 40 00 00 00 00 00
```

### `p_paddr` (8 bytes) {#p_paddr}

A physical address, for systems that care about one. Linux ignores it for normal
programs. By convention it's set to the same value as `p_vaddr`.

```text
78 00 40 00 00 00 00 00
```

### `p_filesz` (8 bytes) {#p_filesz}

How many bytes to take from the file: 14 bytes of string + 37 bytes of code =
51 = `0x33`.

```text
33 00 00 00 00 00 00 00
```

### `p_memsz` (8 bytes) {#p_memsz}

How many bytes the segment takes up in memory. This can be bigger than
`p_filesz`; the extra bytes are filled with zeros. Normal programs use that to
make room for zero-initialized global variables without storing the zeros in
the file. We don't need extra space, so it's the same `0x33`.

```text
33 00 00 00 00 00 00 00
```

### `p_align` (8 bytes) {#p_align}

The kernel loads segments in whole _memory pages_ of 4096 bytes (`0x1000`). For
that to work, a segment's position inside its page has to be the same in the file
and in memory:

```text
p_offset mod 0x1000 = p_vaddr mod 0x1000
0x78     mod 0x1000 = 0x78
0x400078 mod 0x1000 = 0x78
```

The kernel maps the page that starts at file offset `0` to address `0x400000`,
which puts our segment (file offset `0x78`) exactly at `0x400078`.

`p_align` records this page size: `0x1000`.

```text
00 10 00 00 00 00 00 00
```

### The whole program header

```text
01 00 00 00                                       p_type    PT_LOAD
05 00 00 00                                       p_flags   read + execute
78 00 00 00 00 00 00 00                           p_offset  0x78
78 00 40 00 00 00 00 00                           p_vaddr   0x400078
78 00 40 00 00 00 00 00                           p_paddr   0x400078
33 00 00 00 00 00 00 00                           p_filesz  51
33 00 00 00 00 00 00 00                           p_memsz   51
00 10 00 00 00 00 00 00                           p_align   0x1000
```

## Step 3: The string and the machine code

Now we will write the 51 bytes of the segment we just described: the string,
followed by the code.

If you are new to assembly, the first three videos from this playlist are a good start:
[_x86_64 Linux Assembly_](https://www.youtube.com/playlist?list=PLetF-YjXm-sCH6FrTz4AQhfH6INDQvQSn)
by [_@khoraski on YouTube_](https://www.youtube.com/@khoraski).

The program makes two _system calls_: `sys_write` to print the string, and `sys_exit`
to end the program. To make a system call, we put its number in `rax` and its
arguments in `rdi`, `rsi`, `rdx`, then run the `syscall` instruction.

> Machine code can be made smaller by writing to 32-bit registers (`eax`, `edi`,
> `edx`...) instead of 64-bit registers (`rax`, `rdi`, `rdx`...).
>
> Writing to a 32-bit register in x86-64 mode automatically clears the upper 32 bits
> of its corresponding 64-bit register.
>
> For example, `mov eax, 1` instead of `mov rax, 1`.

```text
Hello, World!\n as bytes
> 48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21 0a


----- write(1, 0x400078, 14) -----

0xb8 = mov eax
0x01 = sys_write
mov eax, 1
> b8 01 00 00 00

0xbf = mov edi
0x01 = stdout
mov edi, 1
> bf 01 00 00 00

0x48 = indicates 64-bit operand
0xbe = mov rsi
0x400078 = address of the string
mov rsi, 0x400078
> 48 be 78 00 40 00 00 00 00 00

0xba = mov edx
0x0e = 14 (length of the string)
mov edx, 14
> ba 0e 00 00 00

syscall instruction
> 0f 05


----- exit(0) -----

0xb8 = mov eax
0x3c = 60 = sys_exit
mov eax, 60
> b8 3c 00 00 00

xor rdi, rdi: common idiom to set rdi to 0
> 48 31 ff

syscall instruction
> 0f 05
```

That is 5 + 5 + 10 + 5 + 2 + 5 + 3 + 2 = 37 bytes of code, which together with
the 14-byte string gives the 51 bytes we set in `p_filesz`.

## Putting it all together

To turn the raw hex bytes below into an actual executable, you can use the `xxd`
command.

1. Create a file called `hello.hex` and paste the hex bytes below into it as raw text.

2. Create the binary using `xxd`:

   ```bash
   $ xxd -r -p hello.hex > hello
   ```

3. Give `hello` permission to execute:

   ```bash
   $ chmod +x ./hello
   ```

4. Run your first handmade Linux binary:

   ```bash
   $ ./hello
   Hello, World!
   ```

```hex
7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
02 00
3e 00
01 00 00 00
86 00 40 00 00 00 00 00
40 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00
00 00 00 00
40 00
38 00
01 00
00 00
00 00
00 00

01 00 00 00
05 00 00 00
78 00 00 00 00 00 00 00
78 00 40 00 00 00 00 00
78 00 40 00 00 00 00 00
33 00 00 00 00 00 00 00
33 00 00 00 00 00 00 00
00 10 00 00 00 00 00 00

48 65 6c 6c 6f 2c 20 57 6f 72 6c 64 21 0a
b8 01 00 00 00
bf 01 00 00 00
48 be 78 00 40 00 00 00 00 00
ba 0e 00 00 00
0f 05
b8 3c 00 00 00
48 31 ff
0f 05
```

That's it: 171 bytes, written by hand, and the kernel runs them like any other
program. No compiler, no linker, no `libc`, just an ELF header, one program
header, a string and a few instructions. The next time you type `./main`, you'll
know what the kernel is looking for in those first bytes.

If you want to learn more, [_this video_](https://www.youtube.com/watch?v=nC1U1LJQL8o)
is a really good in-depth walkthrough of the ELF format, and it helped me a lot
while writing this.

The full code is on GitHub: [_handmade-elf_](https://github.com/hitendra4l/handmade-elf).
It's a small Rust program that writes these same 171 bytes, plus the assembly source
the machine code came from.

---
title: "Writing a Linux ELF Binary by Hand"
date: 2026-10-08
tags:
  - linux
  - programming
description: "How an ELF binary is laid out, and how its code and data are stored inside it."
draft: false
---

I wanted to know what actually happens when I type `./main` and a program runs,
down to the bytes sitting in the file. So I decided to build a Linux executable by
hand, one byte at a time, and get the kernel to run it.

Before that can make much sense we need to be clear on what a file is on Linux,
and how anything knows what is inside one. That is what this first part covers.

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
are stored and retrieved, and the filename is how we point at them.

If every file is just bytes, how does anything know that one of them is an image
and another one is code?

## File formats

A file format is an agreement about how the bytes inside a file are arranged and
what they mean. It answers one question: how should a program read these bytes?

A PNG reader knows where to find the header, the image dimensions, the color
information, the compression scheme and the pixel data. A PDF reader knows about
objects, pages and fonts. Neither one can make sense of the other's bytes, because
they were written to different agreements.

## File types

"File type" means different things depending on who is saying it. Most of the
time it just means the category of a file:

- `.jpg` is an image
- `.mp3` is audio

Linux uses the term more narrowly. To the kernel, a file's type is what kind of
filesystem object it is:

| Type          | What it holds                          |
| ------------- | -------------------------------------- |
| Regular file  | Data, like text, images or programs    |
| Directory     | References to other filesystem entries |
| Symbolic link | A pointer to another path              |

There are more, but those three cover most of it. By this definition `.jpg`,
`.pdf`, `.txt` and `.mp3` are all the same thing: regular files.

## "Everything is a file"

This is the line everyone repeats about Unix. What it means in practice is that a
lot of things which are not files on disk still get a path, and still respond to
ordinary reads and writes.

A regular file:

```bash
$ cat hello.txt
```

That reads data from a file on disk.

A device file:

```bash
$ echo "Hello" > /dev/null
```

Nothing gets printed, because `/dev/null` discards everything written to it.

Information from the kernel:

```bash
$ cat /proc/cpuinfo
```

That prints details about the CPU, but `/proc/cpuinfo` is not stored on disk
anywhere. The kernel builds the contents at the moment we read it.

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
identifies them. These are called magic numbers, or magic bytes.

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
so you can spot an ELF file by eye in a hex dump.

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
~/software ❯ file main.rs
main.rs: C source, ASCII text
~/software ❯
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

## What is an ELF binary?

Now that we know what a file is, we will start with ELF and write our own binary
byte by byte, by hand, without any compiler, linker or `libc`.

Code: [github.com/hitendra4l/handmade-elf](https://github.com/hitendra4l/handmade-elf)

ELF stands for **E**xecutable and **L**inkable **F**ormat. It is the format Linux
and most other Unix-like systems use for compiled code, and not just for finished
programs but for everything the toolchain passes around on the way to one.

It comes in three kinds.

**Relocatable files** (`.o`) are what the compiler produces from a single source
file. The code inside is not pinned to any particular address yet, which is what
"relocatable" means. The linker takes several of these and combines them into
something that can actually run.

**Executable files** are finished programs. The addresses are settled, and the
file spells out how the kernel should lay it out in memory when `exec` starts it.

**Shared object files** (`.so`) are used in both places. The linker can link
against one at build time, and the dynamic linker can load one into a process at
startup. That is how a program gets `libc` without carrying its own copy.

The ELF we will write is an executable, and it will print `Hello, World!` when
run. To write it ourselves, we need to understand the format from the
[_ELF specification_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.intro.html).

But before that, let's understand how a hello world program in C works.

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

> All values are 0 because `main.o` is a relocatable object file, not an executable.
> Its final memory addresses haven't been decided yet.

When we inspect the symbol table of `main.o`, `puts` is marked `UND` (undefined), so
we still don't know where `puts` comes from. When we create the binary using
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

Now that we have a rough idea of how this executable works, we can dive into
the layout of the data and how all this information is stored. For the scope of this post we will
only care about "Executable files" and not worry about "Relocatable files" and "Shared object files".

An ELF file has two different ways of describing its contents:

1. Segments: Describe how to load the executable into memory
2. Sections: Describe how the file is logically organized

|                      | Segments                                              | Sections                        |
| -------------------- | ----------------------------------------------------- | ------------------------------- |
| Purpose              | Loading and execution                                 | Linking, debugging, inspection  |
| Used by              | OS ELF loader                                         | Linker, debugger, ELF utilities |
| Required to execute? | Yes, for normal dynamically/static executable loading | No                              |
| Example              | PT_LOAD, PT_INTERP                                    | .text, .data, .bss, .symtab     |

While learning about ELF binaries, we will also stumble upon these 3 terms:

1. **Program Header Table**: This is nothing but an array, and each item in this array
   describes _a segment or other information_ the system needs to prepare the program
   for execution.

2. **Section Header Table**: This is also an array, and each item in this array describes
   _a section_ that the linker, debugger, programmer and other ELF utilities can use.

3. **String Table**: This is a section that holds null-terminated character sequences (strings).
   Section header table entries don't store the section name directly; instead they
   store an index into the String Table, and a program can read from that index
   up to the null terminator to get the section's name. The same concept is also
   used by other string tables, for example to store symbol names.

   Example: `\0.text\0.data\0.bss\0.symtab\0.strtab\0`

> For our use case to create an executable "Hello, World!" binary we don't need
> to worry about _Section Header Table_, _Sections_ and _String Table_.
>
> **NOTE**: We will be discussing the 64-bit architecture and not 32-bit.

# ELF Header (64 bytes):

Contains magic number, size + count info about program and section headers.

It has the following fields:

## 1. `e_ident` (16 bytes):

Size: 16 bytes

| Index / Name      | Value                                     | Notes                                              |
| ----------------- | ----------------------------------------- | -------------------------------------------------- |
| 0 `EI_MAG0`       | `0x7f`                                    | `[DEL]` File Identification                        |
| 1 `EI_MAG1`       | `0x45`                                    | `E` File Identification                            |
| 2 `EI_MAG2`       | `0x4c`                                    | `L` File Identification                            |
| 3 `EI_MAG3`       | `0x46`                                    | `F` File Identification                            |
| 4 `EI_CLASS`      | [_0,1,2_](#`EI_CLASS`)                    | File Class                                         |
| 5 `EI_DATA`       | [_0,1,2_](#`EI_DATA`)                     | Data Encoding                                      |
| 6 `EI_VERSION`    | Always `0x01`                             | File Version (Never changed since adoption of ELF) |
| 7 `EI_OSABI`      | [_`0x00` to `0xff`_](#`EI_OSABI`)         | Operating System / ABI Identification              |
| 8 `EI_ABIVERSION` | See [_`EI_ABIVERSION`_](#`EI_ABIVERSION`) | ABI Version                                        |
| 9 to 15           | `0x00`                                    | Padding Byte                                       |

##### `EI_CLASS`:

The class of the file defines the basic types used by the data structures of the object file container itself.

| Name           | Value | Meaning        |
| -------------- | ----- | -------------- |
| `ELFCLASSNONE` | 0     | Invalid class  |
| `ELFCLASS32`   | 1     | 32-bit objects |
| `ELFCLASS64`   | 2     | 64-bit objects |

- Class `ELFCLASS32` supports machines with 32-bit architectures.
- Class `ELFCLASS64` supports machines with 64-bit architectures.

##### `EI_DATA`:

Specifies the encoding of both the data structures used by object file container
and data contained in object file sections.

| Name          | Value  | Meaning               |
| ------------- | ------ | --------------------- |
| `ELFDATANONE` | `0x00` | Invalid Data Encoding |
| `ELFDATA2LSB` | `0x01` | LSB First             |
| `ELFDATA2MSB` | `0x02` | MSB First             |

##### `EI_OSABI`:

Byte `e_ident[EI_OSABI]` identifies the OS- or ABI-specific ELF extensions used by this file. Some fields in other ELF structures have flags and values that have operating system and/or ABI specific meanings; the interpretation of those fields is determined by the value of this byte. If the object file does not use any extensions, it is recommended that this byte be set to 0.

| Name               | Value       | Meaning                           |
| ------------------ | ----------- | --------------------------------- |
| `ELFOSABI_NONE`    | `0x00`      | No extensions or unspecified      |
| `ELFOSABI_HPUX`    | `0x01`      | Hewlett-Packard HP-UX             |
| `ELFOSABI_NETBSD`  | `0x02`      | NetBSD                            |
| `ELFOSABI_LINUX`   | `0x03`      | Linux                             |
| `ELFOSABI_SOLARIS` | `0x06`      | Sun Solaris                       |
| `ELFOSABI_AIX`     | `0x07`      | AIX                               |
| `ELFOSABI_IRIX`    | `0x08`      | IRIX                              |
| `ELFOSABI_FREEBSD` | `0x09`      | FreeBSD                           |
| `ELFOSABI_TRU64`   | `0x0A`      | Compaq TRU64 UNIX                 |
| `ELFOSABI_MODESTO` | `0x0B`      | Novell Modesto                    |
| `ELFOSABI_OPENBSD` | `0x0C`      | Open BSD                          |
| `ELFOSABI_OPENVMS` | `0x0D`      | Open VMS                          |
| `ELFOSABI_NSK`     | `0x0E`      | Hewlett-Packard Non-Stop Kernel   |
| Others             | `0x40–0xFF` | Architecture-specific value range |

##### `EI_ABIVERSION`:

Byte `e_ident[EI_ABIVERSION]` identifies the version of the ABI to which the object
is targeted. This field is used to distinguish among incompatible versions of an ABI.
The interpretation of this version number is dependent on the ABI identified by the
`EI_OSABI` field. If no values are specified for the `EI_OSABI` field by the processor
supplement or no version values are specified for the ABI determined by a particular
value of the `EI_OSABI` byte, the value `0` shall be used for the `EI_ABIVERSION` byte;
it indicates unspecified.

## 2. `e_type` (2 bytes):

| Name        | Value    | Meaning                   |
| ----------- | -------- | ------------------------- |
| `ET_NONE`   | `0x0000` | No file type              |
| `ET_REL`    | `0x0001` | Relocatable file          |
| `ET_EXEC`   | `0x0002` | Executable file           |
| `ET_DYN`    | `0x0003` | Shared object file        |
| `ET_CORE`   | `0x0004` | Core file                 |
| `ET_LOOS`   | `0xfe00` | Operating system-specific |
| `ET_HIOS`   | `0xfeff` | Operating system-specific |
| `ET_LOPROC` | `0xff00` | Processor-specific        |
| `ET_HIPROC` | `0xffff` | Processor-specific        |

## 3. `e_machine` (2 bytes):

This specifies the required architecture for an individual file.

| Name        | Value            | Meaning                                                                                  |
| ----------- | ---------------- | ---------------------------------------------------------------------------------------- |
| `EM_NONE`   | `0x00`           | No Machine                                                                               |
| `EM_X86_64` | `0x3e`           | AMD x86-64 architecture                                                                  |
| Others      | `0x00` to `0x64` | [_See Here_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.eheader.html#e_machine) |

## 4. `e_version` (4 bytes):

This member identifies the object file version.

| Name         | Value  | Meaning         |
| ------------ | ------ | --------------- |
| `EV_NONE`    | `0x00` | Invalid version |
| `EV_CURRENT` | `0x01` | Current version |

## 5. `e_entry` (8 bytes):

This member gives the virtual address to which the system first transfers control,
thus starting the process. If the file has no associated entry point, this member
holds zero.

## 6. `e_phoff` (8 bytes):

This member holds the program header table's file offset in bytes. If the file
has no program header table, this member holds zero.

## 7. `e_shoff` (8 bytes):

This member holds the section header table's file offset in bytes. If the file
has no section header table, this member holds zero.

## 8. `e_flags` (4 bytes):

This member holds processor-specific flags associated with the file. Flag names
take the form `EF_machine_flag`.

## 9. `e_ehsize` (2 bytes):

This member holds the ELF header's size in bytes.

## 10. `e_phentsize` (2 bytes):

This member holds the size in bytes of one entry in the file's program header
table; all entries are the same size.

## 11. `e_phnum` (2 bytes):

This member holds the number of entries in the program header table. Thus the
product of `e_phentsize` and `e_phnum` gives the table's size in bytes. If a file
has no program header table, `e_phnum` holds the value zero.

## 12. `e_shentsize` (2 bytes):

This member holds a section header's size in bytes. A section header is one entry
in the section header table; all entries are the same size.

## 13. `e_shnum` (2 bytes):

This member holds the number of entries in the section header table. Thus the product
of `e_shentsize` and `e_shnum` gives the section header table's size in bytes. If a
file has no section header table, `e_shnum` holds the value zero.

If the number of sections is greater than or equal to `SHN_LORESERVE` (`0xff00`),
this member has the value zero and the actual number of section header table entries
is contained in the `sh_size` field of the section header at index 0. (Otherwise, the
`sh_size` member of the initial entry contains `0`.)

## 14. `e_shstrndx` (2 bytes):

This member holds the section header table index of the entry associated with the
section name string table. If the file has no section name string table, this member
holds the value `SHN_UNDEF`.

See 'Sections' and 'String Table' above for more information.

If the section name string table section index is greater than or equal to
`SHN_LORESERVE` (`0xff00`), this member has the value `SHN_XINDEX` (`0xffff`)
and the actual index of the section name string table section is contained in the
`sh_link` field of the section header at index `0`. (Otherwise, the `sh_link` member
of the initial entry contains `0`.)

---

This was quite a lot and all this information can also be found [_in here_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.eheader.html).

New terms introduced here that we have not discussed in detail yet are: _Program Headers_, _Section Headers_ and _String Table_.

# Program Header Table and Segments:

A Program Header (56 bytes) has these fields:

## 1. `p_type` (4 bytes):

This member tells what kind of segment this array element describes or how to
interpret the array element's information.

| Name      | Value                                                                                 |
| --------- | ------------------------------------------------------------------------------------- |
| `PT_NULL` | `0x00`                                                                                |
| `PT_LOAD` | `0x01`                                                                                |
| Others    | [_See Here_](https://refspecs.linuxfoundation.org/elf/gabi4+/ch5.pheader.html#p_type) |

- `PT_NULL`: The array element is unused; other member's values are undefined.
  This type lets the program header table have ignored entries.

- `PT_LOAD`: This specifies a loadable segment, described by `p_filesz`
  and `p_memsz`. The bytes from the file are mapped to the beginning of the memory
  segment. If the segment's memory size (`p_memsz`) is larger than the file size
  (`p_filesz`), the "extra" bytes are defined to hold the value 0 and to follow the
  segment's initialized area. The file size may not be larger than the memory size.
  Loadable segment entries in the program header table appear in ascending order,
  sorted on the `p_vaddr` member.

## 2. `p_flags` (4 bytes):

This member gives flags relevant to the segment. Defined flag values appear below.

| Name   | Value  | Meaning |
| ------ | ------ | ------- |
| `PF_X` | `0x01` | Execute |
| `PF_W` | `0x02` | Write   |
| `PF_R` | `0x04` | Read    |

| Flags                | Value  | Exact                | Allowable            |
| -------------------- | ------ | -------------------- | -------------------- |
| none                 | `0x00` | All access denied    | All access denied    |
| `PF_X`               | `0x01` | Execute only         | Read, execute        |
| `PF_W`               | `0x02` | Write only           | Read, write, execute |
| `PF_W`+`PF_X`        | `0x03` | Write, execute       | Read, write, execute |
| `PF_R`               | `0x04` | Read only            | Read, execute        |
| `PF_R`+`PF_X`        | `0x05` | Read, execute        | Read, execute        |
| `PF_R`+`PF_W`        | `0x06` | Read, write          | Read, write, execute |
| `PF_R`+`PF_W`+`PF_X` | `0x07` | Read, write, execute | Read, write, execute |

## 3. `p_offset` (8 bytes):

This member gives the offset from the beginning of the file at which the first byte
of the segment resides.

## 4. `p_vaddr` (8 bytes):

This member gives the virtual address at which the first byte of the segment resides
in memory.

## 5. `p_paddr` (8 bytes):

On systems for which physical addressing is relevant, this member is reserved for
the segment's physical address. Because System V ignores physical addressing for
application programs, this member has unspecified contents for executable files
and shared objects.

## 6. `p_filesz` (8 bytes):

This member gives the number of bytes in the file image of the segment; it may be
zero.

## 7. `p_memsz` (8 bytes):

This member gives the number of bytes in the memory image of the segment; it may
be zero.

## 8. `p_align` (8 bytes):

As "Program Loading" describes in this chapter of the processor supplement, loadable
process segments must have congruent values for `p_vaddr` and `p_offset`, modulo the
page size. This member gives the value to which the segments are aligned in memory
and in the file. Values 0 and 1 mean no alignment is required. Otherwise, `p_align`
should be a positive, integral power of 2, and `p_offset mod p_align = p_vaddr mod p_align`.

---

That is all we need to start writing our own ELF binary by hand. Let's start:

## 1. ELF Header Bytes:

```text
e_ident:
Magic Number:   0x7f 0x45 0x4c 0x46
EI_CLASS:       0x02 => 64 bit binary
EI_DATA:        0x01 => [L]east [S]ignificant [B]yte first (little-endian)
EI_VERSION:     0x01 => version 1 of ELF header
EI_OSABI:       0x00 => unspecified
EI_ABIVERSION:  dependent on EI_OSABI so 0x00
EI_PAD:         padding bytes
  ----------- -- -- -- -- -- --------------------
> 7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00

e_type:
ET_EXEC => Executable
> 02 00

e_machine:
EM_X86_64 => AMD x86-64 architecture
> 3e 00

e_version:
EV_CURRENT => Current Version
> 01 00 00 00

e_entry:
the GNU linker uses `0x400000` as the default start address
0x40_00_86
0x86 = 134 = 64 bytes ELF header + 56 bytes program header + 14 bytes "Hello, World!\n"
> 86 00 40 00 00 00 00 00

e_phoff:
0x40 = 64 = Program Header Table starts right after ELF Header
> 40 00 00 00 00 00 00 00

e_shoff:
0x00 = No Section Header Table
> 00 00 00 00 00 00 00 00

e_flags:
processor-specific flags, none needed for x86-64
> 00 00 00 00

e_ehsize:
0x40 = 64 bytes
> 40 00

e_phentsize:
0x38 = 56 bytes
> 38 00

e_phnum:
0x01 = 1 Program Header
> 01 00

e_shentsize:
no section header so size is 0x00
> 00 00

e_shnum:
0x00 = 0 Section Headers
> 00 00

e_shstrndx:
No Sections => No Section Header String Table
> 00 00
```

## 2. Program Header Table Bytes:

```text
p_type:
PT_LOAD: 0x01
> 01 00 00 00

p_flags:
0x05 = PF_R + PF_X = Read + Execute
> 05 00 00 00

p_offset:
Segment starts right after Program Header Table
0x78 = 120 bytes = 64 bytes ELF Header + 56 bytes Program Header Table
> 78 00 00 00 00 00 00 00

p_vaddr:
`0x400000` + `0x78`
0x78 = 120 bytes = 64 bytes ELF Header + 56 bytes Program Header Table
> 78 00 40 00 00 00 00 00

p_paddr:
same as p_vaddr
> 78 00 40 00 00 00 00 00

p_filesz:
0x33 = 51 bytes = size of machine code
> 33 00 00 00 00 00 00 00

p_memsz:
0x33 = 51 bytes = size of machine code
same size in memory space also
> 33 00 00 00 00 00 00 00

p_align:
Rule: p_offset mod p_align = p_vaddr mod p_align
The kernel maps segments with mmap, which works in whole pages (4096 bytes),
so what really matters is: p_offset mod 0x1000 = p_vaddr mod 0x1000
0x78 mod 0x1000 = 0x78 and 0x400078 mod 0x1000 = 0x78, so the rule holds
The kernel maps the page starting at file offset 0 to 0x400000, which puts
our segment (file offset 0x78) exactly at 0x400078
0x1000 = 4096 byte (page) alignment
> 00 10 00 00 00 00 00 00
```

## 3. Machine Code Segment:

Now we will write the bytes for the 51-byte segment we defined above in the
Program Header Table.

To learn the basics of assembly, you can watch first three videos from this playlist
[_x86_64 Linux Assembly_](https://www.youtube.com/playlist?list=PLetF-YjXm-sCH6FrTz4AQhfH6INDQvQSn)
by [_@khoraski on Youtube_](https://www.youtube.com/@khoraski).

> Machine code can be optimized by writing to 32-bit registers (eax, edi, edx...)
> instead of 64-bit registers (rax, rdi, rdx...).
>
> Writing to a 32-bit register in x86-64 mode automatically clears the upper 32 bits
> of its corresponding 64-bit register.
>
> For example: `mov eax, 1`
> Instead of: `mov rax, 1`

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
0x0e = 14(length of the string)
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

---

# Complete Hex Code (bytes):

To get the actual executable binary from the raw hex bytes below, we can use the
`xxd` command.

1. Create a `hello.hex` and paste the below hex bytes as raw text.

2. Create binary using `xxd`:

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

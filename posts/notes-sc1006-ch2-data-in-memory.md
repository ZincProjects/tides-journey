Chapter 2 of **SC1006** is where the "stored-program" idea from [Chapter 1](/post?slug=notes-sc1006-ch1-intro) gets concrete. If memory is just a long list of numbered bytes, how do numbers, letters, true/false, arrays, strings, structs and pointers all fit into it? This chapter is basically **"what your C variables really look like in RAM"**. It also explains why `sizeof` on a struct sometimes gives you a bigger number than you expect.

## 1. Why software at all?

There are two ways to compute something like `A = (B + C) × D`:

| | Programming in **hardware** | Programming in **software** |
|---|---|---|
| How | Wire an adder straight into a multiplier | A general-purpose unit that can do +, −, ×, ÷, picked by **instruction codes** through an **instruction decoder** |
| Speed | Very fast | Slower, and more complex hardware |
| Flexibility | Fixed. A new formula means new hardware | Change the instructions and you have a new program |

Almost everything we use is the software approach. That gives us two things living in memory:

- **Code:** a sequence of instructions.
- **Data:** the values those instructions work on.

### The stored-program concept: three rules

1. **Instructions and data live in the same memory.**
2. **Memory is addressed by location**, and memory itself doesn't care what type is stored there. A byte is a byte.
3. **Execution is sequential** unless an instruction explicitly changes the flow (a jump or branch).

Rule 2 is the key to this whole chapter. Memory has no idea whether `0x41` is the number 65, the letter `A`, or part of an instruction. **Your program's data types are what give the bytes meaning.**

## 2. The memory hierarchy

Memory comes in levels. The closer to the CPU, the faster and the more expensive per bit:

| Level | What it is | Slide's numbers | Today, roughly |
|---|---|---|---|
| **Registers** | Inside the CPU, run at CPU clock speed | 2–128 registers | Same idea |
| **Cache** | Fast static RAM (SRAM) next to the CPU | 3–20 ns, up to 512 KB | L1 ≈ 1 ns; L3 caches of 32–100+ MB |
| **Main memory** | Dynamic RAM (DRAM), plus ROM for program storage | 30–70 ns, up to 16 GB | 16–64 GB in normal PCs |
| **Secondary storage** | Non-volatile: magnetic disk or flash | 0.03–100 ms, up to 4 TB | SSD ≈ 0.1 ms, HDD ≈ 5–10 ms, many TB |

> **Honest note:** the slide's sizes are from about 2020 and are a bit small now. The *shape* is what matters for the exam: **faster ↔ smaller ↔ more expensive per bit.** Each level exists to hide how slow the level below it is. That's the von Neumann bottleneck fight from Chapter 1 again.

### How main memory is laid out

- Each location holds **one byte (8 bits)** and has a **unique address**.
- You can access any location, in any order, equally fast. That's what "random access" means.
- With **n address lines**, the CPU can reach **2ⁿ bytes**. For example, 16 address lines means 2¹⁶ = 65,536 bytes = **64 KB**.
- Anything bigger than a byte (an `int`, a `double`) is spread across **consecutive addresses**. Which byte goes first is the endianness question in section 3.

## 3. Numbers

### Integers vs floating point

C numbers come in two basic kinds:

- **Integers** (`int`): whole numbers. They can be **signed** or **unsigned**.
- **Floating point** (`float`, `double`): numbers with a fractional part. These are **always signed**. Some simple CPUs don't handle floats at all and need a separate **FPU**. (Floating point gets its own lecture later, in Computer Arithmetic.)

### Signed vs unsigned

Signed integers almost always use **two's complement**. The same 8 bits can mean very different things depending on the type:

| Bits | As `unsigned char` | As `signed char` (2's complement) |
|---|---|---|
| `1111 1111` | 255 | **−1** |
| `0111 1111` | 127 | 127 |
| `1000 0000` | 128 | **−128** |

The rule: if a value can never be negative (a count, a population), use **unsigned** and double your positive range.

### Sizes and ranges

| Type | Bytes | Range |
|---|---|---|
| `signed char` | 1 | −128 → 127 |
| `unsigned char` | 1 | 0 → 255 |
| `short` | 2 | −32,768 → 32,767 |
| `unsigned short` | 2 | 0 → 65,535 |
| `int` | 4 | about ±2.1 billion |
| `unsigned int` | 4 | 0 → about 4.29 billion |
| `long long` | 8 | −2⁶³ → 2⁶³−1 |
| `float` / `double` | 4 / 8 | (later lecture) |

The pattern: *n* bits gives you **2ⁿ values**. Unsigned covers 0 to 2ⁿ−1. Signed covers −2ⁿ⁻¹ to 2ⁿ⁻¹−1.

> **Honest note: "depends on the compiler" is very real.** The slide says `long` is 4 bytes and `long double` is 12. That's true for 32-bit x86. On a **64-bit Linux/macOS** machine with gcc or clang, `long` is **8 bytes** and `long double` is **16**. On **64-bit Windows** (MSVC), `long` stays **4** and `long double` is just **8**. If size matters, use the fixed-width types from `<stdint.h>` (`int32_t`, `uint8_t`, …) and check with `sizeof`. Also, the slide's "±32KB" and "4GB" next to the ranges are just shorthand for 32,768 and 4.29 billion. They're counts, not bytes.

### Endianness: which byte goes first?

A 32-bit number takes 4 bytes, at addresses N to N+3. There are two ways to order them:

![Big endian stores 0x12345678 as 12 34 56 78 from address N upward. Little endian stores it as 78 56 34 12.](/posts/img/endianness.svg)

- **Big endian:** the most significant byte ("big end") goes at the **lowest** address. Reads like how we write numbers. Used by PowerPC, SPARC, the Motorola 68k, and network protocols ("network byte order").
- **Little endian:** the least significant byte goes at the lowest address. Used by **Intel x86** and almost all ARM chips today, so it's what your laptop and phone use.

(The names come from *Gulliver's Travels*. Two kingdoms go to war over which end of a boiled egg to crack first. That's why the slide has an egg on it.)

> **Honest note:** the slide lists the **8051** as little endian. That's arguable. The 8051 has almost no instructions that move multi-byte data, so the order mostly depends on the C compiler, and the most common one (Keil C51) stores multi-byte values **big endian**. Intel x86 and DEC Alpha are safe little-endian examples.

**Why it matters to me (cyber angle):** endianness is everywhere in security work. In a hex dump of an x86 program, the address `0x08049ABC` appears as the bytes `BC 9A 04 08`. Packet headers are big endian, but x86 is little endian, which is why network code calls `htons()` and `htonl()` to convert.

## 4. Characters and Booleans

### Characters

- A `char` takes **1 byte**. Memory just stores a number, and an **encoding standard** decides which character it means.
- The common one is **ASCII**, a **7-bit** code: `0x41` = `'A'`, `0x61` = `'a'`, `0x30` = `'0'`.
- Because a byte has 8 bits, the spare top bit was historically used as a **parity bit** for error checking.

ASCII's nicest property: **letters and digits are contiguous**, so a few simple tricks work:

- Uppercase and lowercase differ by exactly **0x20** (`'A'` = 0x41, `'a'` = 0x61). Flipping that one bit changes case.
- Digit value = character − `'0'`. For example, `'7'` − `'0'` = 7.
- "Is it uppercase?" is just `c >= 'A' && c <= 'Z'`.

Other encodings mentioned in the slides:

- **DEC SIXBIT** (6-bit, 1960s–70s): only 64 symbols, with no lowercase letters and no control characters like line feed, so it wasn't useful for general text.
- **IBM EBCDIC** (8-bit).
- **Unicode:** covers every major living language (Chinese, Japanese and Korean ideographs, emoji…) and is **backward compatible with ASCII**. The slides mention Unicode 13.0 (2020) with 143,859 characters. Newer versions have since pushed it past 150,000.

> **Honest note:** "Unicode is an 8, 16 or 32-bit standard" mixes up two things. **Unicode** is the list of characters, each with a number (a "code point", like U+4E2D for 中). **UTF-8, UTF-16 and UTF-32** are the ways of storing those numbers as bytes. UTF-8 is what the web uses: plain ASCII text stays exactly 1 byte per character, and other characters take 2–4 bytes.

### Booleans

- A Boolean only has two states, but C didn't get a real Boolean type until **C99** (`_Bool`, or `bool` via `<stdbool.h>`). In C23, `bool`, `true` and `false` are finally built-in keywords.
- **In C, 0 is false and any non-zero value is true.**
- It's wasteful: a Boolean needs 1 bit, but memory can't address anything smaller than a byte, so it uses **8 bits**.
- The fix in embedded systems: the **8051** microcontroller has **128 bit-addressable locations**. You can address each individual bit by its own number, which is ideal for keeping track of switches and LEDs.

## 5. Arrays, strings and structs

### Arrays

An array is a block of **consecutive** memory holding values of the **same type**. You find each element from the array's **base address (BA)**:

> **address of `a[n]` = BA + n × sizeof(element)**

So for `short i[3]` (2 bytes each) at BA = 0x102, `i[2]` is at 0x102 + 2×2 = **0x106**.

**2-D arrays** are stored **row by row** ("row-major"): all of row 0, then all of row 1, and so on. For `int k[ROWS][COLS]`:

> **offset of `k[a][b]` = sizeof(int) × (a × COLS + b)**

The slide's example: `int k[3][2]`, so `k[2][1]` is at offset 4 × (2×2 + 1) = **20 bytes**.

### Strings: C vs Pascal

A C string is a `char` array that ends with a **null byte (0x00)**. `"123"` is stored as `31 32 33 00`, which is 4 bytes for 3 characters.

A **Pascal string** stores the **length first** instead: `03 31 32 33`.

The slide asks which is better. Here's the comparison:

| | C string (null-terminated) | Pascal string (length first) |
|---|---|---|
| Finding the length | Walk byte by byte until `0x00`: slow, O(n) | Read the first byte: instant |
| Maximum length | Unlimited | Only 255 if the length is a single byte |
| Can the text contain `0x00`? | No (it would end the string) | Yes |
| Danger | Forget the null byte, or don't check lengths, and you read or write past the end | Safer by design |

**Cyber angle:** the C-string design is behind decades of **buffer overflow** bugs. `strcpy()` keeps copying until it finds a null byte, whether or not the destination has room. That's exactly the kind of bug I'll be hunting later in binary exploitation.

### Structs

A struct groups values of **different types** into consecutive memory, and each member sits at a fixed **offset** from the base address. No memory is used until you actually declare a variable of that struct type.

> **Honest note: the slide's `struct Man` diagram ignores its own alignment rules.** It shows `age` (an `int`) at offset **+1**, straight after a 1-byte `race`. Section 7 of this same chapter says a 4-byte `int` must start on a multiple of 4. A real compiler would add 3 padding bytes, put `age` at **+4** and `name` at **+8**, so `sizeof` comes to 28 bytes, not 25. (Also, in C you'd write `struct Man m;` or use a `typedef`. Plain `Man m;` is C++.)

## 6. Pointers

A **pointer is a variable whose value is an address**.

```c
char c = 'A';      // c lives at, say, 0x0100
char *ptr = &c;    // ptr holds 0x0100
*ptr = 'Z';        // "go to the address in ptr, write 'Z'" → c is now 'Z'
```

- `&c` gives you the **address of** `c`.
- `*ptr` **dereferences**: it means "the thing at that address".
- A pointer's size depends on the **CPU's address size**, *not* on what it points to:
  - On the slide's 16-bit example, every pointer is **2 bytes**.
  - On a 64-bit PC, a `char *` and a `double *` are both **8 bytes**.
- Pointers are why arrays and structs are cheap to pass around. Hand over the base address, and the code works out each element with offsets.

## 7. Data alignment and padding

### The rule

Many CPUs require (or strongly prefer) multi-byte data to start at an address that's a **multiple of its size**. With gcc or MSVC on 64-bit Intel:

| Type | Size | Must start at a multiple of |
|---|---|---|
| `char` | 1 | 1 (anywhere) |
| `short` | 2 | 2 |
| `int`, `float` | 4 | 4 |
| `double`, pointer | 8 | 8 |

### Why it exists: the hardware

The Pentium 4 reads memory **8 bytes at a time** over a 64-bit data bus, using eight 8-bit memory chips side by side.

- The bottom 3 address bits (A2–A0) don't go out on the address bus. Instead, eight **byte-enable** lines (BE0–BE7) choose which of the 8 bytes are wanted.
- So in one memory cycle the CPU can only grab bytes from **one aligned 8-byte block**.
- An 8-byte value that **straddles two blocks** needs **two memory cycles**. That's twice as slow.

How strict this is depends on the **data bus width**:

- An **8-bit** CPU (like the Intel 8080) reads one byte per cycle anyway, so it has **no alignment issues**.
- A **16-bit** bus only cares that multi-byte data starts at an **even** address.

> **Honest note:** "must" depends on the CPU. **x86 will still read misaligned data**, just more slowly (and possibly across two cache lines). Some RISC CPUs and older ARM chips **raise an error or crash** on misaligned access. Compilers add padding so you never have to find out which kind you're on.

### Padding in structs

To keep every member aligned, the compiler inserts unused **padding bytes**. Member order matters a lot:

![rec1 (char, int, char[2]) takes 12 bytes with 5 bytes of padding. rec2 (int, char, char[2]) takes 8 bytes with 1 byte of padding.](/posts/img/struct-padding.svg)

- **`rec1` (`char c; int i; char d[2];`):**
  - `c` at +0, then **3 bytes of padding** so `i` can start at +4.
  - `d` at +8 and +9, then **2 bytes of padding at the end**.
  - Total: **12 bytes**.
- **`rec2` (`int i; char c; char d[2];`):** same members, largest first, needs just **1** padding byte at the end. Total: **8 bytes**.

**Why pad the end at all?** So that in an array like `rec1 t[10]`, every element's `int` still lands on a multiple of 4. The struct's size is rounded up to a multiple of its **largest member's alignment**.

**Takeaway:** order struct members from **largest to smallest** and you usually waste the least memory.

## 8. Chapter 2 in eight lines

1. Software programming = general hardware + instruction codes. Flexible but slower than fixed hardware.
2. Stored program: code and data share memory, memory is just numbered bytes, and execution is sequential.
3. Hierarchy: registers → cache → main memory → storage. Each step down is bigger, slower and cheaper per bit.
4. *n* address lines → 2ⁿ bytes of addressable memory.
5. Integers can be signed (two's complement) or unsigned. More bytes = more range. Sizes depend on the compiler.
6. Multi-byte values are stored **big** or **little endian**. x86 is little endian.
7. `char` + ASCII for text. Booleans use a whole byte (0 = false). Arrays and structs are accessed with **base address + offset**. Pointers hold addresses, and their size depends on the CPU.
8. Alignment means padding. Order struct members large → small.

## Practice questions

Answers are at the bottom.

1. A CPU has **20 address lines** and byte-addressable memory. How much memory can it address?
2. What value does the bit pattern `1000 0001` represent as (a) an `unsigned char` and (b) a `signed char`?
3. Show how `0xCAFEBABE` is stored at addresses 0x200–0x203 on (a) a big-endian and (b) a little-endian machine.
4. `short s[5]` starts at address 0x1000. What is the address of `s[3]`?
5. `int k[4][3]` starts at 0x2000 (4-byte ints). What is the address of `k[2][1]`?
6. How many bytes does the C string `"HELLO"` take? How many as a Pascal string?
7. Using ASCII, what single operation turns `'g'` into `'G'`? What is `'9' - '0'`?
8. On a 64-bit PC, what are `sizeof(char *)` and `sizeof(double *)`? Why are they the same?
9. On a 64-bit machine with the alignment rules above, what is `sizeof` for this struct, and how would you reorder it to make it smaller?
   ```c
   struct demo { char a; double b; short c; };
   ```
10. Why does an 8-bit processor like the Intel 8080 have no data alignment issues, while a Pentium 4 does?

---

**Answers**

1. 2²⁰ = 1,048,576 bytes = **1 MB**.
2. (a) **129**. (b) **−127**. In two's complement: 129 − 256 = −127.
3. (a) Big endian: 0x200=`CA`, 0x201=`FE`, 0x202=`BA`, 0x203=`BE`. (b) Little endian: 0x200=`BE`, 0x201=`BA`, 0x202=`FE`, 0x203=`CA`.
4. 0x1000 + 3 × 2 = **0x1006**.
5. Offset = 4 × (2 × 3 + 1) = 28 = 0x1C. Address = **0x201C**.
6. C string: **6 bytes** (5 letters + `0x00`). Pascal string: **6 bytes** (1 length byte + 5 letters). The difference is *how* you find the length, not how much space it takes.
7. Clear bit 5, i.e. subtract **0x20**: `'g'` (0x67) − 0x20 = `'G'` (0x47). And `'9' - '0'` = 0x39 − 0x30 = **9**.
8. Both are **8 bytes**. A pointer holds an address, and every address on that CPU is the same size whatever it points to.
9. As written:
   - `a` at 0, then 7 bytes of padding, `b` at 8–15, `c` at 16–17.
   - 6 bytes of end padding round the total up to a multiple of 8.
   - So the size is **24 bytes**.

   Reorder largest-first (`double b; short c; char a;`): 8 + 2 + 1 = 11, then 5 bytes of end padding → **16 bytes**.
10. The 8080 has an **8-bit data bus**, so it fetches one byte per cycle no matter where the data starts. The Pentium 4 fetches 8 bytes per cycle from one aligned 8-byte block. A value that crosses a block boundary needs **two cycles**.

---

**Next:** Chapter 3, Instruction Organisation. If data is laid out like this, what do the *instructions* themselves look like in memory?

— Tides

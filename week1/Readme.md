# Week 1: RISC-V Toolchain, Disassembly, Spike Debugging and Data-Type Limits

This week covers the basic RISC-V workflow:

1. Write a C program (sum of numbers from 1 to N) and run it **natively** with `gcc`.
2. Cross-compile the same program with the **RISC-V GCC toolchain** and **disassemble** it with `objdump`.
3. Run it on the **Spike** simulator and use Spike's **interactive debug mode** to step through instructions and watch registers.
4. Find the **highest and lowest values** of `signed long long` and the highest value of `unsigned long long` on a 64-bit RISC-V target.

---

## 1. Environment

| Item | Details |
|---|---|
| Host | Windows with Oracle VirtualBox |
| Guest OS | Ubuntu Linux (VM `vsdworkshop`, user `vsdsquadron`) |
| Native compiler | `gcc` (for the Ubuntu VM itself) |
| Cross compiler | `riscv64-unknown-elf-gcc` (RISC-V GNU toolchain) |
| Disassembler | `riscv64-unknown-elf-objdump` |
| Simulator | `spike` with proxy kernel `pk` |
| Editor | Leafpad |
| Target | `-march=rv64i`, `-mabi=lp64` |

---

## 2. Task 1: Sum of Numbers from 1 to N

### 2.1 Source code: `sum1ton.c`

```c
#include <stdio.h>

int main() {
    int i, sum = 0, n = 5;
    for (i = 1; i <= n; ++i) {
        sum += i;
    }
    printf("Sum of numbers from 1 to %d is %d", n, sum);
    return 0;
}
```

![sum1ton.c in Leafpad](images/01_sum1ton_c_source.png)

| Line | Explanation |
|---|---|
| `int i, sum = 0, n = 5;` | `i` is the loop counter, `sum` is the accumulator, `n` is the upper limit. |
| `for (i = 1; i <= n; ++i)` | Loops from 1 up to and including 5. |
| `sum += i;` | Adds the current number to the running total. |
| `printf(...)` | Prints the result. |
| `return 0;` | Tells the OS the program finished successfully. |

Expected result: 1 + 2 + 3 + 4 + 5 = **15**.

> The `printf` has no `\n`, so the shell prompt appears right after the output (visible in the screenshot below). Adding `\n` at the end of the string fixes this.

### 2.2 Native compile and run

```bash
leafpad sum1ton.c &      # open the file in the editor (background job)
gcc sum1ton.c            # compile for the host machine -> a.out
./a.out                  # run
```

Output:

```
Sum of numbers from 1 to 5 is 15
```

![Native gcc run](images/02_native_gcc_run.png)

- `leafpad ... &` runs the editor in the background so the terminal stays usable. The line `[4] Done leafpad sum1ton.c` appears when the editor is closed.
- `Gtk-Message: Failed to load module "canberra-gtk-module"` is a harmless warning about a missing sound module.
- `gcc` with no `-o` produces the default executable name `a.out`.

### 2.3 Cross-compile for RISC-V

The RISC-V build used the same source with the RISC-V compiler:

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

> The exact compile command for `sum1ton.o` is not visible in the screenshots. The `-O1` flags above match the commands used for the other programs this week, and the disassembly (`main` at `0x10184`) is consistent with an `-O1` build. Adjust if you used something else.

| Option | Meaning |
|---|---|
| `-O1` | Basic optimization level. |
| `-mabi=lp64` | 64-bit ABI (`long` and pointers are 64-bit, `int` is 32-bit). |
| `-march=rv64i` | Base 64-bit integer instruction set only. |
| `-o sum1ton.o` | Output file name (a fully linked ELF executable despite the `.o` name). |

### 2.4 Disassembly with `objdump`

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

- `-d` disassembles the executable sections.
- `| less` lets you scroll through the long output (press `q` to quit).

#### Start of the `.text` section

![objdump start](images/03_objdump_start_section.png)

The output begins with `sum1ton.o: file format elf64-littleriscv`, meaning a 64-bit little-endian RISC-V ELF. The first functions are runtime startup code, not your code:

| Address | Function | Purpose |
|---|---|---|
| `0x100b0` | `register_fini` | Registers cleanup functions to run at exit. |
| `0x100cc` | `_start` | Real program entry point: sets up `gp`, clears BSS with `memset`, registers `atexit` handlers, runs init functions, then calls `main`. |
| `0x10110` | `__do_global_dtors_aux` | Runs global destructors at exit. |

Key lines in `_start`:

| Address | Instruction | Meaning |
|---|---|---|
| `100fc` | `lw a0,0(sp)` | `a0 = argc` (loaded from the stack) |
| `10100` | `addi a1,sp,8` | `a1 = argv` |
| `10104` | `li a2,0` | `a2 = envp` (none) |
| `10108` | `jal ra,10184 <main>` | **Call `main`** |
| `1010c` | `j 101c4 <exit>` | Exit after `main` returns |

#### The `main` function

![main disassembly](images/04_objdump_main.png)

`main` is at address **`0x10184`**:

| Address | Machine code | Instruction | What it does |
|---|---|---|---|
| `10184` | `ff010113` | `addi sp,sp,-16` | Allocate 16 bytes of stack. |
| `10188` | `00113423` | `sd ra,8(sp)` | Save return address (needed because `main` calls `printf`). |
| `1018c` | `00f00613` | `li a2,15` | `a2 = 15`, the **sum**, third argument of `printf`. |
| `10190` | `00500593` | `li a1,5` | `a1 = 5`, the value of `n`, second argument. |
| `10194` | `00021537` | `lui a0,0x21` | Upper bits of the format-string address. |
| `10198` | `18050513` | `addi a0,a0,384` | `a0 = 0x21180`, address of the format string (first argument). |
| `1019c` | `26c000ef` | `jal ra,10408 <printf>` | Call `printf`. |
| `101a0` | `00000513` | `li a0,0` | Return value 0. |
| `101a4` | `00813083` | `ld ra,8(sp)` | Restore return address. |
| `101a8` | `01010113` | `addi sp,sp,16` | Free the stack space. |
| `101ac` | `00008067` | `ret` | Return to `_start`. |

**Important observation: there is no loop in the assembly.** The compiler worked out that the sum is 15 **at compile time** and simply loads the constant (`li a2,15`). So `main` is only **11 instructions**, and the `for` loop disappeared entirely. This is *constant folding* done by the optimizer.

**Calling convention check:** `printf(fmt, n, sum)` receives `a0 = fmt`, `a1 = 5`, `a2 = 15`.

#### Library code after `main`

![libgcc routines](images/05_objdump_libgcc_routines.png)

Further down, `objdump` shows statically linked support routines such as `__moddi3`, `__udivdi3` and `__clzdi2`. These come from `libgcc`. Because the program is statically linked, library code is included in the executable, which is why the disassembly is so long compared with the 11 instructions of `main`.

---

## 3. Task 2: Running on Spike and Debugging

### 3.1 Normal run

```bash
spike pk sum1ton.o
```

Output: `bbl loader` followed by the program's output.

### 3.2 Debug mode: `spike -d`

```bash
spike -d pk sum1ton.o
```

`-d` starts Spike in **interactive debug mode**. A `:` prompt appears where you can control execution.

![Spike debug, until pc](images/06_spike_debug_until.png)

Commands used:

| Command | Meaning |
|---|---|
| `until pc 0 <address>` | Run core 0 until its program counter reaches `<address>`. Used with `100b0` and with `10184` (the address of `main`). |
| *(Enter)* | Execute one instruction and show it. |
| `reg 0 <name>` | Print register `<name>` of core 0 (e.g. `reg 0 a2`). |

Both runs ended with `Sum of numbers from 1 to 5 is 15`.

> In the screenshot the typed command echoes as `until pc o to 100b0`. The correct syntax is `until pc 0 100b0` (the core number is the digit zero). Use `until pc 0 10184` to stop at `main`.

### 3.3 Stepping through instructions and watching registers

![Spike register stepping](images/07_spike_debug_registers.png)

This screenshot is from a version of the program with **n = 100** (the native run above it prints `Sum of numbers from 1 to 100 is 5050`). Here, `reg 0 a2` is printed before and after each executed instruction:

| PC | Machine code | Instruction | Register after |
|---|---|---|---|
| (start) | n/a | n/a | `a2 = 0x0000000000000000` |
| `0x100b0` | `0x00001637` | `lui a2, 0x1` | `a2 = 0x0000000000001000` |
| `0x100b4` | `0x00021537` | `lui a0, 0x21` | `a0 = 0x0000000000021000` |
| `0x100b8` | `0xff010113` | `addi sp, sp, -16` | `sp = 0x0000000007fe9b40` |

What this shows:
- `lui rd, imm` loads `imm << 12` into the register: `0x1 << 12 = 0x1000` and `0x21 << 12 = 0x21000`.
- `a2` begins to hold the constant 5050 (`0x13BA`) that the compiler pre-computed, again showing constant folding.
- `a0` is being set up as the address of the format string (same `lui 0x21` pattern as before).
- `sp` is decreased by 16 to create the stack frame.
- The first `main` instruction here is at `0x100b0`, a different address from `0x10184` in section 2.4, because this binary was built differently (see the notes below).

The last command in that screenshot, `riscv64-unknown-elf-objdump -d sum1ton.o | less`, opens the disassembly for the same file.

---

## 4. Task 3: Highest and Lowest Values of 64-bit Integer Types

### 4.1 Signed: `signedHighest.c`

```c
#include <stdio.h>
#include <limits.h>

int main() {
    long long int max = LLONG_MAX;
    long long int min = LLONG_MIN;

    printf("Highest number represented by signed long long int is %lld\n", max);
    printf("Lowest number represented by signed long long int is %lld\n", min);

    return 0;
}
```

![signedHighest.c](images/08_signed_program.png)

The file was created with a **here-document**: `cat > signedHighest.c <<'EOF' ... EOF` writes everything typed until the line `EOF` into the file. The quotes around `'EOF'` stop the shell from expanding anything inside.

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

Output:

```
Highest number represented by signed long long int is 9223372036854775807
Lowest number represented by signed long long int is -9223372036854775808
```

![signed output](images/09_signed_spike_output.png)

| Value | Formula | Result |
|---|---|---|
| Highest | 2^63 - 1 | 9,223,372,036,854,775,807 |
| Lowest | -2^63 | -9,223,372,036,854,775,808 |

A signed 64-bit integer uses one bit for the sign (two's complement), leaving 63 bits for magnitude. `LLONG_MAX` and `LLONG_MIN` come from `<limits.h>`. `%lld` is the `printf` format for `long long`.

### 4.2 Unsigned: `unsignedHighest.c`

```c
#include <stdio.h>
#include <math.h>

int main() {
    unsigned long long int max = (unsigned long long int)(pow(2,64) - 1);

    printf("Highest number represented by unsigned long long int is %llu\n", max);

    return 0;
}
```

![unsignedHighest.c](images/10_unsigned_program.png)

```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
file unsignedHighest.o
spike pk unsignedHighest.o
```

`file` output:

```
unsignedHighest.o: ELF 64-bit LSB executable, UCB RISC-V, version 1 (SYSV), statically linked, with debug_info, not stripped
```

| Part | Meaning |
|---|---|
| `ELF 64-bit LSB executable` | 64-bit, little-endian, runnable executable (not a plain object file). |
| `UCB RISC-V` | Built for the RISC-V architecture. |
| `statically linked` | Libraries are inside the file (no shared libraries needed). |
| `with debug_info, not stripped` | Contains debug symbols and the symbol table. |

Output:

```
Highest number represented by unsigned long long int is 18446744073709551615
```

![unsigned output](images/11_unsigned_spike_output.png)

Highest unsigned value = 2^64 - 1 = **18,446,744,073,709,551,615**.

> **Caveat:** `pow(2,64)` is a `double`, and 2^64 is just outside the range of `unsigned long long`. Converting an out-of-range double to an integer is technically undefined behaviour in C. It printed the right value here because the RISC-V conversion instruction saturates to the maximum. The safe and portable way is `ULLONG_MAX` from `<limits.h>`, or `~0ULL`.

### 4.3 Summary of limits (64-bit, RV64)

| Type | Minimum | Maximum |
|---|---|---|
| `signed long long` | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| `unsigned long long` | 0 | 18,446,744,073,709,551,615 |

---

## 5. Command Cheat-Sheet

```bash
# Native build and run
gcc sum1ton.c && ./a.out

# RISC-V build
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c

# Inspect the binary
file sum1ton.o
riscv64-unknown-elf-objdump -d sum1ton.o | less

# Run on Spike
spike pk sum1ton.o

# Debug on Spike
spike -d pk sum1ton.o
#   : until pc 0 10184      (run until main)
#   : <Enter>               (step one instruction)
#   : reg 0 a2              (print register a2)
```

---

## 6. Notes and Observations

- **Native vs RISC-V binaries:** a RISC-V executable cannot run directly on the x86 Ubuntu VM. The line `./sum1ton.o` printing `5050` in the Spike screenshot therefore must come from a **native** build, while the RISC-V build of the same file is run through `spike`.
- **Two builds of `sum1ton`:** the screenshots show an `n = 5` version (sum 15, `main` at `0x10184`) and an `n = 100` version (sum 5050, first instruction at `0x100b0`). The different `main` address suggests different optimization flags; `-Ofast`-style builds placed `main` at `0x100b0` in the Week 2 work.
- **Optimization removes loops:** at `-O1` and above, GCC replaced the whole `for` loop with a constant. To see the actual loop instructions (`add`, `addi`, `blt`), compile with `-O0` or read the Week 2 hand-written assembly.
- **Startup code:** programs don't begin at `main`. `_start` prepares the runtime, calls `main`, and then calls `exit`.
- **Pager keys in `less`:** space = next page, `b` = back, `/text` = search, `q` = quit.

---

## 7. What I Learned

- Compiling natively with `gcc` versus cross-compiling with `riscv64-unknown-elf-gcc`.
- What `-march`, `-mabi` and `-O1` do.
- Reading RISC-V disassembly: addresses, machine code, mnemonics, `jal`, `ret`, stack setup.
- The RISC-V calling convention: arguments in `a0`-`a7`, return address in `ra`, stack pointer `sp`.
- How compiler optimization (constant folding) changes the generated code.
- Using Spike's debug mode (`until`, `reg`, single-stepping) to watch registers change.
- Limits of 64-bit signed and unsigned integers and where the numbers come from.
- How to check a binary's type with the `file` command.

---

## 8. Conclusion

The Week 1 programs compiled, ran and disassembled correctly on the RISC-V toolchain. The sum program printed **15** (and **5050** for n = 100), the compiler optimized the loop away into a constant, Spike's debug mode let me watch the registers change instruction by instruction, and the integer-limit programs confirmed the 64-bit ranges:

- signed: -9223372036854775808 to 9223372036854775807
- unsigned: 0 to 18446744073709551615
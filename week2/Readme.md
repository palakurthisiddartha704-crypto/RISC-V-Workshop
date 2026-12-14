# Week 2: Sum of Numbers 1 to 9 using C + RISC-V Assembly

This project calls a **hand-written RISC-V assembly function** (`load.S`) from a **C program** (`1to9_custom.c`). The program is compiled with the RISC-V GCC toolchain, run on the **Spike** ISA simulator with the **proxy kernel (pk)**, and then disassembled to see how the compiler turned the C code into machine instructions.

**Result:** `Sum of number from 1 to 9 is 45`

---

## 1. Objectives

- Write a C program that calls a function implemented in assembly.
- Write a RISC-V assembly function that follows the standard calling convention (ABI).
- Compile C and assembly together using `riscv64-unknown-elf-gcc`.
- Run the executable on the Spike simulator.
- Read the disassembly to understand registers, function calls and the stack.

---

## 2. Environment

| Item | Details |
|---|---|
| Host | Windows with Oracle VirtualBox |
| Guest OS | Ubuntu Linux (VM name: `vsdworkshop`, user: `vsdsquadron`) |
| Compiler | `riscv64-unknown-elf-gcc` (RISC-V GNU toolchain) |
| Simulator | `spike` (RISC-V ISA simulator) |
| Proxy kernel | `pk` (from `riscv-pk`, located at `~/riscv_toolchain/riscv-pk/build`) |
| Editor | Leafpad (`leafpad 1to9_custom.c &`) |
| Target | `-march=rv64i`, `-mabi=lp64` (64-bit base integer ISA) |

---

## 3. Project Files

| File | Purpose |
|---|---|
| `1to9_custom.c` | C program: `main()` calls `load()` and prints the result |
| `load.S` | RISC-V assembly: implements the `load()` function (the summing loop) |
| `1to9_custom.o` | Output executable (an ELF file produced by the compiler and linker) |

---

## 4. Source Code Explained

### 4.1 `1to9_custom.c`

```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;

    result = load(0x0, count+1);

    printf("Sum of number from 1 to %d is %d\n", count, result);
}
```

![C program](images/1_c_program.png)

| Line | Explanation |
|---|---|
| `#include <stdio.h>` | Needed for `printf`. |
| `extern int load(int x, int y);` | Declares that `load` is defined **in another file** (the assembly file). The linker connects the two. `x` is the start value and `y` is the loop limit. |
| `int result = 0;` | Variable that will hold the sum. |
| `int count = 9;` | The last number to add (we want 1 to 9). |
| `load(0x0, count+1)` | Calls the assembly function with `x = 0` and `y = 10`. The loop runs while `i < 10`, so it adds 0, 1, 2, ..., 9. |
| `printf(...)` | Prints `count` (9) and `result` (45). |

> Adding `0` does not change the sum, so summing 0 to 9 gives the same answer as 1 to 9.

### 4.2 `load.S`

```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero      # a4 = a0 + 0  -> sum = x (starts at 0)
    add  a2, a1, zero      # a2 = a1 + 0  -> limit = y (10)
    add  a3, a0, zero      # a3 = a0 + 0  -> i = x (0)

loop:
    add  a4, a4, a3        # sum = sum + i
    addi a3, a3, 1         # i = i + 1
    blt  a3, a2, loop      # if (i < limit) goto loop
    add  a0, a4, zero      # a0 = sum (return value)
    ret                    # return to caller
```

![load.S](images/3_load_S.png)

**Directives**

| Directive | Meaning |
|---|---|
| `.section .text` | Put the following code in the code (`.text`) section. |
| `.global load` | Make the label `load` visible to the linker so C can call it. |
| `.type load, @function` | Marks `load` as a function symbol. |

**Registers used (RISC-V ABI)**

| Register | ABI role | Used here as |
|---|---|---|
| `a0` | 1st argument / return value | Input `x` (0); later holds the returned sum |
| `a1` | 2nd argument | Input `y` (10) |
| `a2` | argument/temporary | Loop limit (10) |
| `a3` | argument/temporary | Loop counter `i` |
| `a4` | argument/temporary | Running sum |
| `zero` (x0) | Hard-wired 0 | Used to copy registers with `add rd, rs, zero` |
| `ra` | Return address | Used by `ret` to jump back to `main` |

**Equivalent C code**

```c
int load(int x, int y) {
    int sum = x;
    int i = x;
    do {
        sum += i;
        i++;
    } while (i < y);
    return sum;
}
```

**Instruction reference**

| Instruction | Type | Description |
|---|---|---|
| `add rd, rs1, rs2` | R-type | `rd = rs1 + rs2` |
| `addi rd, rs1, imm` | I-type | `rd = rs1 + imm` |
| `blt rs1, rs2, label` | B-type | Branch to `label` if `rs1 < rs2` (signed) |
| `ret` | Pseudo | Same as `jalr zero, 0(ra)`: return to the caller |

### 4.3 Step-by-step trace of the loop

Starting values: `a0 = 0`, `a1 = 10`, so `sum = 0`, `limit = 10`, `i = 0`.

| Iteration | `i` (before) | `sum` after `sum += i` | `i` after `i++` | `i < 10`? |
|:-:|:-:|:-:|:-:|:-:|
| 1 | 0 | 0 | 1 | yes |
| 2 | 1 | 1 | 2 | yes |
| 3 | 2 | 3 | 3 | yes |
| 4 | 3 | 6 | 4 | yes |
| 5 | 4 | 10 | 5 | yes |
| 6 | 5 | 15 | 6 | yes |
| 7 | 6 | 21 | 7 | yes |
| 8 | 7 | 28 | 8 | yes |
| 9 | 8 | 36 | 9 | yes |
| 10 | 9 | **45** | 10 | **no, exit** |

After the loop, `add a0, a4, zero` copies 45 into `a0`, and `ret` returns to `main`.

---

## 5. Build and Run

### 5.1 Compile (C + assembly together)

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

| Option | Meaning |
|---|---|
| `riscv64-unknown-elf-gcc` | Cross-compiler: builds RISC-V 64-bit code on the host machine. |
| `-Ofast` | Highest optimization level (also enables `-O3` and fast-math). |
| `-mabi=lp64` | 64-bit ABI: `long` and pointers are 64-bit, `int` is 32-bit. |
| `-march=rv64i` | Use only the base 64-bit integer instruction set (no multiply, atomic, float or compressed instructions). |
| `-o 1to9_custom.o` | Name of the output file. |
| `1to9_custom.c load.S` | Input sources. GCC compiles the C file, assembles the `.S` file and links them. |

> **Note:** although the output is named `.o`, it is a fully linked **executable ELF** (`elf64-littleriscv`), not just an object file. The name works, but `1to9_custom.elf` or `1to9_custom.out` would be more conventional.

### 5.2 Run on Spike

```bash
spike pk 1to9_custom.o
```

| Part | Meaning |
|---|---|
| `spike` | The RISC-V ISA simulator. |
| `pk` | Proxy kernel: handles system calls (such as `printf` output) for the bare-metal program, since there is no real OS. |
| `1to9_custom.o` | The executable to run. |

### 5.3 Output

```
bbl loader
Sum of number from 1 to 9 is 45
```

![Spike output](images/4_spike_output.png)

`bbl loader` is the boot message from the proxy kernel. The second line is the program's output, and **45 = 1+2+...+9** is correct.

---

## 6. Disassembly Analysis

The executable was disassembled (typically with `riscv64-unknown-elf-objdump -d 1to9_custom.o | less`, which matches the `:` pager prompt in the screenshot) to see the actual machine code.

![Disassembly](images/2_disassembly.png)

### 6.1 `main` at address `0x100b0`

| Address | Machine code | Instruction | What it does |
|---|---|---|---|
| `100b0` | `ff010113` | `addi sp,sp,-16` | Allocate 16 bytes on the stack. |
| `100b4` | `00a00593` | `li a1,10` | `a1 = 10` (the compiler already computed `count+1`). |
| `100b8` | `00000513` | `li a0,0` | `a0 = 0` (first argument `x`). |
| `100bc` | `00113423` | `sd ra,8(sp)` | Save the return address on the stack, because `main` makes calls. |
| `100c0` | `0fc000ef` | `jal ra,101bc <load>` | Call `load`; `ra` is set to the next instruction. |
| `100c4` | `00050613` | `mv a2,a0` | Move the returned sum into `a2` (3rd argument for `printf`). |
| `100c8` | `00021537` | `lui a0,0x21` | Upper bits of the format-string address. |
| `100cc` | `00900593` | `li a1,9` | `a1 = 9` (2nd `printf` argument, `count`). |
| `100d0` | `1a050513` | `addi a0,a0,416` | `a0 = 0x211a0`, the address of the format string. |
| `100d4` | `360000ef` | `jal ra,10434 <printf>` | Call `printf`. |
| `100d8` | `00813083` | `ld ra,8(sp)` | Restore the return address. |
| `100dc` | `00000513` | `li a0,0` | Return value of `main` = 0. |
| `100e0` | `01010113` | `addi sp,sp,16` | Free the stack space. |
| `100e4` | `00008067` | `ret` | Return from `main`. |

### 6.2 Key observations

1. **Compiler optimization at work.** The C code says `count+1`, but the disassembly shows `li a1,10`. With `-Ofast`, GCC computed `9 + 1` at compile time.
2. **Calling convention in action.** Arguments go in `a0`, `a1`, `a2`, and the return value comes back in `a0`.
   - `load(0, 10)` receives `a0 = 0`, `a1 = 10`.
   - `printf(fmt, 9, result)` receives `a0 = fmt address`, `a1 = 9`, `a2 = result`.
3. **Stack frame.** `sp` is decreased by 16 at the start and restored at the end. `ra` is saved because `jal` overwrites it when calling `load` and `printf`.
4. **Address building.** `lui` + `addi` builds the 32-bit address `0x211a0` of the string. A single instruction cannot hold a full 32-bit constant.
5. **`jal` call mechanism.** `jal ra, <label>` jumps to the function and stores the return address in `ra`; the callee's `ret` uses it to come back.
6. **Startup code.** The screenshot also shows `register_fini` (at `0x100e8`) and `_start` (at `0x10104`). These come from the C runtime: `_start` sets up the global pointer (`gp`), clears the BSS section with `memset`, registers exit handlers with `atexit`, and then calls `main`. This is why a program does not begin at `main` directly.

---

## 7. How to Reproduce

```bash
# 1. Go to the folder containing the source files
cd ~

# 2. (Optional) view or edit the sources
leafpad 1to9_custom.c &
cat 1to9_custom.c
cat load.S

# 3. Compile
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S

# 4. Run on Spike
spike pk 1to9_custom.o

# 5. Disassemble
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

---

## 8. Notes and Troubleshooting

- **`Gtk-Message: Failed to load module "canberra-gtk-module"`** (seen when opening Leafpad): a harmless GTK warning about a missing sound module. It does not affect the work.
- **`spike pk` not found:** make sure `spike` is in your `PATH` and that `pk` is built in `riscv-pk/build`. If needed, use the full path, e.g. `spike ~/riscv_toolchain/riscv-pk/build/pk 1to9_custom.o`.
- **Missing newline at end of files:** in the `cat` output the shell prompt appears right after `}` and `ret`, meaning those files have no trailing newline. It works fine, but adding one is good practice.
- **Result is for 0 to 9:** the loop starts at `x = 0`. To sum exactly 1 to 9 you could call `load(1, 10)`, which gives the same 45 because adding 0 changes nothing.

---

## 9. What I Learned

- How a C function can call an assembly routine using `extern`, `.global` and the linker.
- The RISC-V calling convention: `a0`-`a7` for arguments, `a0` for the return value, `ra` for the return address, `sp` for the stack.
- How to write a loop with `add`, `addi` and `blt`.
- How to compile for a specific architecture (`-march`, `-mabi`) and run on Spike with `pk`.
- How to read disassembly: addresses, machine code, instructions, and how the compiler optimizes (constant folding with `-Ofast`).
- That a program has startup code (`_start`) that runs before `main`.

---

## 10. Conclusion

The custom assembly function `load` correctly sums the integers from 0 to 9 (equivalent to 1 to 9) and returns **45** to the C program, which prints:

```
Sum of number from 1 to 9 is 45
```

The disassembly confirms the ABI was followed correctly and that the compiler's optimization produced compact, efficient RISC-V code.
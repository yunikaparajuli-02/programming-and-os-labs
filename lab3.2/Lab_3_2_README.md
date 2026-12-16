# Lab 3.2 — Mapping Process Runtime Topography Using Low-Level Hardware Debugging Infrastructure

**Handout:** `OS_3.2_Lab.pdf`

## Introduction and objectives

This lab investigates the BSS, Heap and Stack regions of a running Linux process using GDB and readelf. It demonstrates how to find virtual address boundaries, inspect variable values and understand process isolation.

**Source file:** `demo.c`

## Task A — Building with Debugging Symbols

```bash
cat demo.c
gcc -g demo.c -o demo
./demo
```

The program declares an uninitialized global `bss_global_var` (initial value 0), a local `stack_local_var` initialized to 42 and heap memory containing 99. The `-g` option includes debugging information.

**Evidence:** [Attach source code, compilation with -g and program output.]

## Task B — Setting Boundaries and Runtime Positioning

Start GDB from the shell:

```bash
gdb ./demo
```

At the GDB prompt:

```gdb
break 23
run
```

The breakpoint moves to line 24 if line 23 is a comment. This pauses the program before `free(heap_ptr)`, allowing memory to be inspected while it is still allocated.

| Variable | Expected value | Actual address from Task B |
|---|---:|---|
| bss_global_var | 0 | [Enter] |
| stack_local_var | 42 | [Enter] |
| *heap_ptr | 99 | [Enter address printed as Heap (Dynamic)] |

**Evidence:** [Attach breakpoint and runtime address screenshot.]

## Task C — Mapping Static BSS Segment Bounds

Continue in the same paused GDB session:

```gdb
info files
print &bss_global_var
```

The `info files` output lists section boundaries for the executable. Locate .bss for the main executable and compare it with the actual variable address.

```
[.bss start] <= [bss_global_var address] < [.bss end]
```

**Result:** [Yes/No after checking actual addresses].

**Finding:** An uninitialized global integer is zero-initialized and is normally placed in the .bss section.

**Evidence:** [Attach info files and print &bss_global_var output.]

## Additional step — Inspecting Program Headers with readelf (Section IV-D)

In a second Kali terminal, run:

```bash
cd ~/LAB3.2
readelf -l demo
```

Alternatively, inside GDB use `shell readelf -l demo` if the debugger's working directory contains the executable.

**Finding:** `readelf -l` shows the executable's program headers and section-to-segment mapping. The .bss section is normally associated with a writable LOAD segment; its zero-initialized space can contribute to memory size without requiring corresponding bytes in the executable file. GDB shows the runtime addresses, which may differ from the addresses in the ELF file due to relocation of a position-independent executable.

During the practical work, the existing source and executable were copied into `~/LAB3.2` without recompiling or interrupting the original GDB session, allowing this command to be run from a second terminal.

**Evidence:** [Attach readelf output, particularly the section-to-segment mapping.]

## Task D — Extracting OS Kernel Address Tables (Section IV-E)

Return to the original GDB session while the program is still paused.

```gdb
info proc mappings
```

Identify the `[heap]` and `[stack]` rows. Record their start and end virtual addresses together with the .bss section boundaries from Task C. The end address is exclusive.

### Required memory address matrix

| Region | Start virtual address | End virtual address (exclusive) |
|---|---|---|
| .bss | [Enter from info files] | [Enter from info files] |
| [heap] | [Enter from info proc mappings] | [Enter from info proc mappings] |
| [stack] | [Enter from info proc mappings] | [Enter from info proc mappings] |

**Finding:** The kernel provides separate virtual memory mappings for heap and stack. The typical Linux layout places the stack at higher addresses than the heap.

**Evidence:** [Attach info proc mappings screenshots showing both heap and stack boundaries.]

## Task E — Auditing Local Register States and Low-Level Cells (Section IV-F)

```gdb
print stack_local_var
print &stack_local_var
x/4wx $sp
print heap_ptr
x/1wd heap_ptr
```

| Command | Expected result or meaning |
|---|---|
| `print stack_local_var` | 42 |
| `print &stack_local_var` | [Actual stack variable address] |
| `x/4wx $sp` | Four hexadecimal 4-byte words starting at the current stack pointer; [record actual output] |
| `print heap_ptr` | [Actual heap address] |
| `x/1wd heap_ptr` | 99 |

The hexadecimal value `0x2a` represents 42, but it need not be among the first four words at `$sp`; the exact stack frame layout depends on the compiler and architecture.

### Required explanation: What does x/1wd mean?

- `x` — examine memory at the given address.
- `1` — display one unit of memory.
- `w` — use a four-byte word as the unit.
- `d` — display the value in signed decimal format.

Therefore, `x/1wd heap_ptr` examines one four-byte word at the address held by `heap_ptr` and displays its signed decimal value. The expected result is 99.

**Evidence:** [Attach all five GDB commands and outputs.]

### Finish the debugging session

```gdb
continue
quit
```

The program releases the allocated memory with `free(heap_ptr)` and exits normally. GDB then closes.

**Evidence:** [Attach screenshot of normal termination and quitting GDB.]

## Post-lab technical assessment questions

### 1. Based on the addresses extracted during runtime, prove mathematically that the stack and heap migrate toward one another during process expansion cycles.

In the typical Linux layout, the traditional brk-based heap expands toward higher virtual addresses, while the stack grows toward lower addresses. Let H be the upper heap boundary and S be the lower stack boundary. The gap between these boundaries is G = S - H.

Use the actual boundaries recorded in Task D:

```
H = [actual heap end]
S = [actual stack start]
G = S - H = [calculate hexadecimal or decimal difference] bytes
```

If the heap expands upward by h bytes and the stack expands downward by s bytes, the new gap becomes:

```
G_new = (S - s) - (H + h)
      = G - (s + h)
```

For positive h and s, the gap decreases, mathematically explaining why these regions grow toward one another in the traditional layout.

**Limitation:** A single mapping snapshot establishes relative positions and the current gap, not movement over time. This lab's program does not deliberately produce repeated expansion cycles. An empirical proof would require measurements before and after controlled growth within the same process. Allocations made using mmap can also occupy other regions, so not every malloc allocation extends the traditional heap.

### 2. If the application is run simultaneously in two separate terminals, will both programs display exactly the same or unique address locations? Explain using Virtual Memory Spaces and process isolation.

Separate processes have independent virtual address spaces. Address Space Layout Randomization (ASLR) usually causes executable, heap and stack addresses to vary between normal runs, so the displayed addresses may differ. However, identical virtual addresses are possible, especially when ASLR is disabled or layouts coincide. They do not imply that the two processes share the same physical memory: the operating system and memory management unit translate each process's virtual addresses using its own mappings and enforce process isolation. GDB often disables randomization for programs it launches, so repeated debugging addresses may be more consistent than normal executions.

**Optional comparison from two normal terminal runs:**

| Region | Run 1 address | Run 2 address |
|---|---|---|
| BSS variable | [Enter if tested] | [Enter if tested] |
| Stack variable | [Enter if tested] | [Enter if tested] |
| Heap allocation | [Enter if tested] | [Enter if tested] |

The supplied program exits quickly; these optional readings can be collected from separate runs. To observe simultaneous live processes, use separate paused debugger sessions, noting GDB's ASLR behavior.

## Conclusion

This lab demonstrates how GDB and readelf reveal the memory layout of a Linux process. BSS holds zero-initialized global data, the stack holds local variables, and the heap holds dynamically allocated data. The debugger makes it possible to inspect both virtual addresses and values directly.

## Submission checklist

- [ ] `demo.c` and successful `gcc -g` compilation screenshot.
- [ ] Breakpoint and runtime addresses.
- [ ] BSS range and variable-address verification.
- [ ] readelf program headers.
- [ ] Heap and stack mapping screenshots.
- [ ] Completed BSS, heap and stack start/end address matrix.
- [ ] Stack and heap inspection commands and output.
- [ ] Explanation of x/1wd.
- [ ] Normal termination screenshot.
- [ ] Both post-lab assessment answers.

**Before submitting:** Replace placeholders with actual virtual addresses and screenshots. The expected values are based on the program; no unobserved runtime addresses have been invented.

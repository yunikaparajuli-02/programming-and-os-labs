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
| bss_global_var | 0 | Not recorded |
| stack_local_var | 42 | Not recorded |
| *heap_ptr | 99 | Not recorded |

## Task C — Mapping Static BSS Segment Bounds

Continue in the same paused GDB session:

```gdb
info files
print &bss_global_var
```

The `info files` output lists section boundaries for the executable. Locate .bss for the main executable and compare it with the actual variable address.

```
bss_start <= global_address < bss_end
```

**Result:** Not recorded.

**Finding:** An uninitialized global integer is zero-initialized and is normally placed in the .bss section.

## Additional step — Inspecting Program Headers with readelf (Section IV-D)

In a second Kali terminal, run:

```bash
cd ~/LAB3.2
readelf -l demo
```

Alternatively, inside GDB use `shell readelf -l demo` if the debugger's working directory contains the executable.

**Finding:** `readelf -l` shows the executable's program headers and section-to-segment mapping. The .bss section is normally associated with a writable LOAD segment; its zero-initialized space can contribute to memory size without requiring corresponding bytes in the executable file. GDB shows the runtime addresses, which may differ from the addresses in the ELF file due to relocation of a position-independent executable.

## Task D — Extracting OS Kernel Address Tables (Section IV-E)

Return to the original GDB session while the program is still paused.

```gdb
info proc mappings
```

Identify the `[heap]` and `[stack]` rows. Record their start and end virtual addresses together with the .bss section boundaries from Task C. The end address is exclusive.

### Memory address matrix

| Region | Start virtual address | End virtual address (exclusive) |
|---|---|---|
| .bss | Not recorded | Not recorded |
| [heap] | Not recorded | Not recorded |
| [stack] | Not recorded | Not recorded |

**Finding:** The kernel provides separate virtual memory mappings for heap and stack. The typical Linux layout places the stack at higher addresses than the heap.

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
| `print &stack_local_var` | Not recorded |
| `x/4wx $sp` | Four hexadecimal 4-byte words starting at the current stack pointer |
| `print heap_ptr` | Not recorded |
| `x/1wd heap_ptr` | 99 |

The hexadecimal value `0x2a` represents 42, but it need not be among the first four words at `$sp`; the exact stack frame layout depends on the compiler and architecture.

### Explanation: What does x/1wd mean?

- `x` — examine memory at the given address.
- `1` — display one unit of memory.
- `w` — use a four-byte word as the unit.
- `d` — display the value in signed decimal format.

Therefore, `x/1wd heap_ptr` examines one four-byte word at the address held by `heap_ptr` and displays its signed decimal value. The expected result is 99.

### Finish the debugging session

```gdb
continue
quit
```

The program releases the allocated memory with `free(heap_ptr)` and exits normally. GDB then closes.

## Post-lab technical assessment questions

### 1. Based on the addresses extracted during runtime, prove mathematically that the stack and heap migrate toward one another during process expansion cycles.

In the typical Linux layout, the traditional brk-based heap expands toward higher virtual addresses, while the stack grows toward lower addresses. Let H be the upper heap boundary and S be the lower stack boundary. The gap between these boundaries is G = S - H.

Use the actual boundaries recorded in Task D:

```
H = heap end address
S = stack start address
G = S - H = gap in bytes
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
| BSS variable | Not recorded | Not recorded |
| Stack variable | Not recorded | Not recorded |
| Heap allocation | Not recorded | Not recorded |

The supplied program exits quickly; these optional readings can be collected from separate runs. To observe simultaneous live processes, use separate paused debugger sessions, noting GDB's ASLR behavior.

## Conclusion

This lab demonstrates how GDB and readelf reveal the memory layout of a Linux process. BSS holds zero-initialized global data, the stack holds local variables, and the heap holds dynamically allocated data. The debugger makes it possible to inspect both virtual addresses and values directly.

# Lab 3 — Data Types and OS Memory Management

**Handout:** `OS_3_Lab.pdf`

## Introduction

This lab explores C data type sizes and the virtual memory layout of Linux processes. It explains how global, static, local and dynamically allocated variables are stored in different memory regions.

## Objectives

- Observe data type sizes using `sizeof()` and compare them with Table I of the handout.
- Identify the Data, BSS, Stack and Heap memory regions.
- Calculate the virtual address difference between a stack variable and heap allocation.
- Understand how a pointer accesses dynamically allocated memory.

## Task 1 — Data Type Size Exploration (Lab 1 in the handout)

**Source file:** `datatype_sizes.c`

```bash
cat datatype_sizes.c
gcc datatype_sizes.c -o datatype_sizes
./datatype_sizes
uname -m
```

The program uses `sizeof()` to print the number of bytes occupied by each type. The original example was extended with `unsigned int` and `long long` to meet the exercise requirements.

### Comparison with Table I

| Data type | Typical 32-bit Linux | Typical 64-bit ARM Linux | Actual output (bytes) |
|---|---:|---:|---|
| char | 1 | 1 | [Enter] |
| int | 4 | 4 | [Enter] |
| float | 4 | 4 | [Enter] |
| double | 8 | 8 | [Enter] |
| long | 4 | 8 | [Enter] |
| unsigned int | 4 | 4 | [Enter] |
| long long | 8 | 8 | [Enter] |
| pointer (int*) | 4 | 8 | [Enter] |

The unsigned int row supplements Table I. The other values are consistent with the handout's typical 32-bit and 64-bit models. Actual C type sizes depend on the platform ABI and compiler.

### Question: Why might sizeof(long) differ between 32-bit and 64-bit systems?

The size of `long` depends on the C data model used by the system. Typical 32-bit Linux systems use a four-byte long, while 64-bit ARM Linux uses an eight-byte long, which can represent a larger range of integer values.

**Evidence:** [Attach .c source file, screenshot of successful compilation and screenshot of program output.]

## Task 2 — Memory Segment Address Mapping (Lab 2 in the handout)

**Source file:** `memory_segments.c`

```bash
cat memory_segments.c
gcc memory_segments.c -o memory_segments
./memory_segments
```

The program prints the addresses of initialized globals, an uninitialized global, a local variable, a static local variable, a pointer and dynamically allocated data. The `uintptr_t` calculation was added to calculate the required stack–heap address difference without directly subtracting unrelated C pointers.

### Memory segment labels and observations

| Variable or expression | Memory segment | Actual virtual address |
|---|---|---|
| `&global_var` | Data | [Enter] |
| `&bss_var` | BSS | [Enter] |
| `&local_var` | Stack | [Enter] |
| `&local_static` | Data | [Enter] |
| `&heap_var` | Stack (pointer itself) | [Enter] |
| `heap_var` | Heap (allocated data) | [Enter] |

### Question 1: Which segment has the highest addresses?

The stack typically has the highest addresses among the variables printed in this exercise. Compare the actual hexadecimal addresses to confirm.

**Highest observed address and segment:** [Enter from screenshot]

### Question 2: Which segment has the lowest addresses?

The initialized Data and BSS regions typically occupy the lower addresses among the printed variables. Compare all the actual values to identify the lowest address. The code/text section is not printed by this program.

**Lowest observed address and segment:** [Enter from screenshot]

### Question 3: Calculate the address difference between stack and heap.

The program calculates the absolute numerical difference between the virtual address of `local_var` and the heap address stored in `heap_var`.

```
Stack address = [actual &local_var]
Heap address  = [actual heap_var]
Difference    = |Stack address - Heap address|
              = [actual Stack-Heap Difference output] bytes
```

This is a distance in virtual address space, not the amount of RAM being used.

### Observation (2–3 sentences)

Local variables and the pointer variable are stored on the stack, while the dynamically allocated integer is stored on the heap. Initialized global and static variables are stored in Data, and the uninitialized global is stored in BSS. The printed addresses demonstrate that these variables occupy different regions of the virtual process address space.

**Evidence:** [Attach source code and screenshot of compilation, addresses, segment labels and calculated difference.]

## Task 3 — Pointer and Heap Memory Allocation (additional example)

**Source file:** `pointer_heap.c`

```bash
cat pointer_heap.c
gcc pointer_heap.c -o pointer_heap
./pointer_heap
```

**Finding:** `malloc(sizeof(int))` allocates storage for an integer on the heap. The local pointer `forheap` resides on the stack and holds the address of the allocated memory. The expression `*forheap = 30` stores the integer 30 at that address. The added allocation failure check prevents dereferencing a null pointer, and `free(forheap)` releases the allocated memory.

| Output | Actual result |
|---|---|
| Address of pointer (STACK) | [Enter] |
| Address of data (HEAP) | [Enter] |
| Value stored | 30 (expected; confirm) |

**Evidence:** [Attach screenshot of source, compilation and output if including this additional example.]

## Conclusion

The lab demonstrates how data type sizes affect storage and how Linux organizes process memory. It also explains the difference between stack variables and dynamically allocated heap data and shows how pointers connect these regions.

## Submission checklist

- [ ] `datatype_sizes.c` and `memory_segments.c` source files.
- [ ] Successful compilation and output screenshots.
- [ ] Comparison with Table I and answer about sizeof(long).
- [ ] Memory addresses labeled, highest and lowest identified, and stack–heap difference recorded.
- [ ] Two to three sentences explaining observations.
- [ ] Optional additional pointer example (`pointer_heap.c`) and its screenshot.

**Before submitting:** Replace every placeholder with your actual results. The PDF requires two laboratory exercises; Task 3 above is the extra practical example we completed.

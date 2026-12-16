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
| char | 1 | 1 | Not recorded |
| int | 4 | 4 | Not recorded |
| float | 4 | 4 | Not recorded |
| double | 8 | 8 | Not recorded |
| long | 4 | 8 | Not recorded |
| unsigned int | 4 | 4 | Not recorded |
| long long | 8 | 8 | Not recorded |
| pointer (int*) | 4 | 8 | Not recorded |

The unsigned int row supplements Table I. The other values are consistent with the handout's typical 32-bit and 64-bit models. Actual C type sizes depend on the platform ABI and compiler.

### Question: Why might sizeof(long) differ between 32-bit and 64-bit systems?

The size of `long` depends on the C data model used by the system. Typical 32-bit Linux systems use a four-byte long, while 64-bit ARM Linux uses an eight-byte long, which can represent a larger range of integer values.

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
| `&global_var` | Data | Not recorded |
| `&bss_var` | BSS | Not recorded |
| `&local_var` | Stack | Not recorded |
| `&local_static` | Data | Not recorded |
| `&heap_var` | Stack (pointer itself) | Not recorded |
| `heap_var` | Heap (allocated data) | Not recorded |

### Question 1: Which segment has the highest addresses?

The stack typically has the highest addresses among the variables printed in this exercise. Compare the actual hexadecimal addresses to confirm.

**Highest observed address and segment:** Not recorded

### Question 2: Which segment has the lowest addresses?

The initialized Data and BSS regions typically occupy the lower addresses among the printed variables. Compare all the actual values to identify the lowest address. The code/text section is not printed by this program.

**Lowest observed address and segment:** Not recorded

### Question 3: Calculate the address difference between stack and heap.

The program calculates the absolute numerical difference between the virtual address of `local_var` and the heap address stored in `heap_var`.

```
Stack address = address of local_var
Heap address  = address of allocated heap memory
Difference    = |Stack address - Heap address|
              = absolute difference in bytes
```

This is a distance in virtual address space, not the amount of RAM being used.

### Observation (2–3 sentences)

Local variables and the pointer variable are stored on the stack, while the dynamically allocated integer is stored on the heap. Initialized global and static variables are stored in Data, and the uninitialized global is stored in BSS. The printed addresses demonstrate that these variables occupy different regions of the virtual process address space.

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
| Address of pointer (STACK) | Not recorded |
| Address of data (HEAP) | Not recorded |
| Value stored | 30 (expected) |

## Conclusion

The lab demonstrates how data type sizes affect storage and how Linux organizes process memory. It also explains the difference between stack variables and dynamically allocated heap data and shows how pointers connect these regions.

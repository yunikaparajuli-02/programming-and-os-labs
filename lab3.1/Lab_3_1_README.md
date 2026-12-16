# Lab 3.1 — Auditing of Text and Initialized Data Segments via Hardware Disassembly

**Handout:** `OS_3.1_Lab.pdf`

## Introduction and objectives

This lab uses GDB to investigate executable instructions, read-only constants and initialized global data. The goal is to identify the .text, .rodata and .data section boundaries, verify that runtime addresses fall within the correct sections, and determine the system's byte ordering.

**Source file:** `demo2.c`

## Task A — Building with Debugging Symbols

```bash
cat demo2.c
gcc -g demo2.c -o demo2
./demo2
```

The `-g` flag includes source-level debugging information so GDB can identify variable names and source lines. The program contains the initialized integer `data_global_var = 0x12345678`, the string literal referenced by `text_string_literal`, and the function `check_execution()`.

**Evidence:** [Attach successful compilation with `-g` and program output. The earlier screenshot without `-g` does not by itself meet this requirement.]

## Task B — Setting Breakpoints and Runtime Positioning

Start GDB from the shell:

```bash
gdb ./demo2
```

Then enter these at the GDB prompt:

```gdb
break 22
run
```

Keep the program paused until Tasks C and D are complete.

### Verification questions — Task B

**1. Based on the host library trace, identify the specific hardware architecture layout running this binary environment.**

The expected architecture is AArch64 (ARM64), a 64-bit ARM architecture, as indicated by the `aarch64-linux-gnu` host library path. Confirm using the actual GDB output.

**2. Record the absolute runtime address pointer generated for the initialized global data variable.**

`data_global_var` address = [Enter actual address from Task B output].

**3. Contrast the pointer address of the Data segment against the Text Code (Function) location. Which block sits lower in the address layout?**

In the handout's example, the Text Code address is lower than the Data address. Compare the actual hexadecimal values from the same paused process:

- Text Code address (`check_execution`) = [Enter]
- Data address (`data_global_var`) = [Enter]
- Lower address = [Enter after comparison]

**4. Explain why GDB noted a breakpoint execution match at line 23 when the assignment instruction specified line 22.**

Line 22 is a comment and does not produce machine instructions. GDB moves the requested breakpoint to the next executable source line, which is line 23 in the supplied program.

**Evidence:** [Attach breakpoint, run output and all three addresses.]

## Task C — Mapping Static Text and Data Section Bounds

Continue in the same paused GDB session:

```gdb
info files
```

Locate the section ranges belonging to the main executable `demo2`, not shared libraries. Section endpoints are exclusive.

### Required section address matrix

| Section | Start address | End address (exclusive) | Runtime object address |
|---|---|---|---|
| .text | [Enter] | [Enter] | [check_execution address] |
| .rodata | [Enter] | [Enter] | [string literal address] |
| .data | [Enter] | [Enter] | [data_global_var address] |
| .bss | [Enter] | [Enter] | Not required |

### Verification questions — Task C

**1. What information does the file type descriptor elf64-........... reveal about the hardware platform's structural address sizing and byte serialization constraints?**

The expected descriptor `elf64-littleaarch64` indicates a 64-bit ELF binary for the AArch64 architecture using little-endian byte ordering. The ELF class describes the file's 64-bit format, not the number of usable physical address bits.

**Actual file type:** [Enter from info files]

**2. Extract the boundary limits allocated to the .text section. Does the runtime address of check_execution fit inside this map range?**

The function is expected to reside in .text. Verify by substituting actual addresses:

```
[.text start] <= [check_execution address] < [.text end]
```

**Result:** [Yes/No after comparing]

**3. Locate the boundary space mapped to the .rodata segment. Verify mathematically if the string literal pointer address falls within this section.**

The address held by `text_string_literal` should fall within .rodata, where the literal is stored. The pointer variable's own address is a different value.

```
[.rodata start] <= [string literal address] < [.rodata end]
```

**Result:** [Yes/No after comparing]

**4. Locate the boundary parameters allocated to the .data section. Does the global variable address fit within this sector map?**

`data_global_var` is an initialized writable global and should reside in .data.

```
[.data start] <= [data_global_var address] < [.data end]
```

**Result:** [Yes/No after comparing]

**5. Analyze the relative positions of the .data and .bss sections. Which segment occupies the lower memory range?**

The handout example places .data below .bss. Verify that ordering using the recorded section ranges. **Actual result:** [Enter].

**Evidence:** [Attach info files screenshots showing the file type and all required section ranges.]

## Task D — Auditing Initialized Data Memory Layouts

```gdb
print &data_global_var
x/wx &data_global_var
x/4bx &data_global_var
print text_string_literal
x/s text_string_literal
print &text_string_literal
```

The byte-wise command `x/4bx` was added to provide direct evidence of endianness, because displaying a four-byte word does not reveal the byte order on its own.

### Verification question — Review the output of the examine command

| Command or item | Expected or actual result |
|---|---|
| `print &data_global_var` | [Actual global address] |
| `x/wx &data_global_var` | 0x12345678 (expected; record actual) |
| `x/4bx &data_global_var` | 0x78 0x56 0x34 0x12 (expected; record actual) |
| `print text_string_literal` | [Actual literal address] |
| `x/s text_string_literal` | " Text_Segment_Verification" (expected) |
| `print &text_string_literal` | [Actual pointer variable address] |

The word-sized examine command displays the numerical value `0x12345678`. The byte-sized command examines four consecutive bytes from the lowest address to the highest. On a little-endian system these are `0x78 0x56 0x34 0x12`. The string pointer refers to the literal in .rodata, while the writable global pointer itself is normally stored in initialized data.

**Evidence:** [Attach all six commands and outputs.]

## Task E — Workspace Demobilization

```gdb
continue
quit
```

The program resumes, prints its final message and exits normally. `quit` closes GDB.

**Evidence:** [Attach screenshot of successful termination.]

## Post-lab technical assessment questions

### 1. Does your system use Little-Endian or Big-Endian serialization? Justify using raw hex results.

The expected system uses little-endian byte ordering. The integer `0x12345678` is stored as `78 56 34 12` from the lowest to the highest byte address. The least significant byte (`78`) appears first, confirming little-endian storage if the actual output matches.

| Memory location | Expected byte |
|---|---|
| Address + 0 | 0x78 |
| Address + 1 | 0x56 |
| Address + 2 | 0x34 |
| Address + 3 | 0x12 |

**Actual byte sequence:** [Enter from x/4bx output].

### 2. Why isolate .text from .rodata if both are read-only? Discuss I-Cache and memory paging access profiles.

The .text section contains executable instructions, which the processor fetches through its instruction path and typically caches in the instruction cache (I-Cache). The .rodata section contains constant data, which is read through the data access path and normally cached in the data cache. Keeping code and constants in separate sections allows the loader to assign suitable page permissions: executable code can be read and executed, while constant data can be read without execution permission when mapped separately. This improves protection and allows different access patterns to be handled appropriately. ELF sections can share loadable pages depending on the linker layout, so separate sections do not always imply separate page mappings.

## Conclusion

The lab demonstrates how GDB can connect source variables and functions to their runtime memory locations. Section boundaries and byte-wise inspection provide evidence of executable organization and memory byte ordering.

## Submission checklist

- [ ] Successful `gcc -g` screenshot and source file.
- [ ] Task B breakpoint and runtime addresses.
- [ ] Task C section boundaries and mathematical range checks.
- [ ] Task D hexadecimal word, individual bytes and string inspection.
- [ ] Task E normal termination screenshot.
- [ ] All verification questions and post-lab answers.
- [ ] Structured section address matrix completed with actual results.

**Before submitting:** Fill all placeholders from your own screenshots. Example and expected values above are not independent verification of your runtime results.

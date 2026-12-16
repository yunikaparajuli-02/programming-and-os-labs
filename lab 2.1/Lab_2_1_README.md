# Lab 2.1 — C Libraries, Linking, and ELF Executable Structure

**Handout:** `Lab_2.1.pdf` (printed title: Lab 2)

## Introduction

This lab demonstrates how C programs use header files and compiled libraries, how static and dynamic linking differ, and how ELF executables can be inspected using Linux tools.

## Objectives

- Locate C header files and compiled libraries.
- Compare static and dynamically linked executables.
- Inspect ELF headers, program headers and dynamic entries.
- Identify shared library dependencies using `ldd`.

## Task 1 — Process Information

**Source file:** `procinfo.c`

```bash
cat procinfo.c
gcc procinfo.c -o procinfo
./procinfo
```

**Finding:** `getpid()` and `getppid()` provide process identity. `time()`, `localtime()` and `asctime()` obtain and format the current time. `printf()` displays the information. The executable path line prints the literal `/proc/self/exe` as in the handout; it does not resolve the executable filename.

**Evidence:** [Attach source code, successful compilation and output screenshot.]

## Task 2 — C Header Files

```bash
ls /usr/include/stdio.h /usr/include/unistd.h
grep "printf" /usr/include/stdio.h | head -2
grep "extern int printf" /usr/include/stdio.h
grep "getpid" /usr/include/unistd.h | head -2
```

**Finding:** Header files contain declarations that allow the compiler to check and call library functions. `stdio.h` declares standard I/O functions, while `unistd.h` declares POSIX functions such as `getpid()`.

**Evidence:** [Attach screenshot of header paths and declarations.]

## Task 3 — Compiled Libraries

```bash
uname -m
ls /lib/aarch64-linux-gnu/libc.so*
ls /usr/lib/aarch64-linux-gnu/libc.a
```

**Finding:** `libc.a` is a static archive containing compiled object code. `libc.so.6` is the shared C library. The ARM64 paths above were used for Kali on Apple Silicon instead of the handout's x86-64 paths. Record the exact paths shown on your system.

**Evidence:** [Attach screenshot of architecture and library paths.]

## Task 4 — Static and Dynamic Linking

```bash
gcc -static procinfo.c -o procinfo_static
gcc procinfo.c -o procinfo_dynamic
ls -lh procinfo_static procinfo_dynamic
./procinfo_static
./procinfo_dynamic
```

**Finding:** The static executable includes required library code, making it generally larger. The dynamic executable depends on shared libraries at runtime and is usually smaller. Both should perform the same process-information task.

| Executable | Actual file size |
|---|---|
| procinfo_static | [Enter from screenshot] |
| procinfo_dynamic | [Enter from screenshot] |

**Evidence:** [Attach compilation, size comparison and execution screenshots.]

## Task 5 — ELF Headers

```bash
readelf -h procinfo_dynamic
readelf -h procinfo_static
```

**Finding:** The ELF header identifies the binary format, architecture, byte order, executable type and entry point. ARM64 binaries typically show ELF64 and AArch64. A default position-independent executable usually has type DYN; a conventional static executable has type EXEC. Type alone does not prove how a binary is linked.

**Evidence:** [Attach both ELF header outputs.]

## Task 6 — Program Headers

```bash
readelf -l procinfo_dynamic
readelf -l procinfo_dynamic | grep interpreter
readelf -lW procinfo_dynamic | grep LOAD
readelf -lW procinfo_dynamic | grep GNU_STACK
readelf -l procinfo_static
```

**Finding:** Program headers guide the OS loader in mapping segments into memory. INTERP identifies the dynamic linker, LOAD identifies loadable segments, and GNU_STACK indicates stack permissions. R, W and E mean read, write and execute. A non-executable stack normally has RW permissions. A conventional fully static executable does not need an interpreter.

**Evidence:** [Attach program header and permission screenshots.]

## Task 7 — Dynamic Section

```bash
readelf -d procinfo_dynamic
readelf -d procinfo_dynamic | grep NEEDED
readelf -d procinfo_static
```

**Finding:** NEEDED entries identify required shared libraries, such as `libc.so.6`. The conventional static binary is expected to have no dynamic section. Verify this in your output.

**Evidence:** [Attach dynamic section and static comparison screenshots.]

## Task 8 — Shared Library Dependencies

```bash
ldd procinfo_dynamic
ldd procinfo_static
ls -lh
```

**Finding:** `ldd` shows resolved shared library paths for the dynamic executable. The static executable should report `not a dynamic executable` or an equivalent indication. ARM64 typically uses `/lib/ld-linux-aarch64.so.1` as the interpreter.

**Evidence:** [Attach screenshots of both ldd outputs and final files.]

## Knowledge check questions

### 1. What is the fundamental difference between a C header file and a shared library?

A header file (`.h`) provides declarations, macros and type definitions used during compilation. A shared library (`.so`) contains compiled code used by programs at runtime. For example, `stdio.h` declares `printf()`, and `libc.so.6` supplies its implementation.

### 2. What is static and dynamic linking?

Static linking copies required code from static libraries into the executable when it is built. Dynamic linking leaves references to shared libraries that are resolved by the dynamic loader at runtime. Static executables are usually larger, while dynamic executables are smaller and require compatible shared libraries.

### 3. What is an ELF Header? Write down the commands to check headers.

ELF means Executable and Linkable Format. Its header describes the file's architecture, class, byte order, type and entry point. The relevant commands are:

```bash
readelf -h procinfo_dynamic   # ELF header
readelf -l procinfo_dynamic   # Program headers
readelf -d procinfo_dynamic   # Dynamic section
ldd procinfo_dynamic          # Shared library dependencies
```

### 4. What does bookmark mean? Provide an example.

A bookmark is a saved reference that enables quick access to a resource or location. For example, bookmarking `/usr/include/` in the Kali file manager makes it easier to return to the C header files. The handout does not define bookmarks, so this answer uses the general computing meaning.

### 5. Create proper documentation of your findings and push it into GitHub.

Include the source code, practical findings, actual terminal screenshots, knowledge check answers and conclusion. Upload the documentation and source code to your personal repository.

## Conclusion

This lab explains how headers, compiled libraries and ELF structures work together to execute C programs. Static and dynamic linking have different storage and runtime requirements, while `readelf` and `ldd` help inspect those differences.

## Submission checklist

- [ ] `procinfo.c` source file.
- [ ] Screenshots and findings for all eight practical tasks.
- [ ] Actual executable sizes and library paths recorded.
- [ ] Knowledge check answers and documentation.
- [ ] GitHub upload.

**GitHub repository:** [Insert link]

**Before submitting:** Replace placeholders and confirm expected findings using actual results. The handout requires documentation and GitHub submission but does not prescribe an exact report layout or require flowcharts.

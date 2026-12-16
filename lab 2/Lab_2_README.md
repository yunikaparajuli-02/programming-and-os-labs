# Lab 2 — Investigating Process Lifecycles and OS Interaction

**Handout:** `Lab_2.pdf` (the printed title says Lab 3: Investigating Process Lifecycles and OS Interaction)

## Introduction

This lab explores how Linux manages C programs as processes. It demonstrates process monitoring, process identity, exit status, standard input/output and conditional termination.

## Objectives

- Run and monitor a background process.
- Identify a process ID (PID) and parent process ID (PPID).
- Understand how exit codes communicate success and failure.
- Use standard input and output and control execution through user input.

## Task 1 — The Long-Running Process

**Source file:** `task1_alive.c`

The program prints a starting message, uses a loop with `sleep(1)` for 30 seconds, and prints a finishing message before returning 0.

```bash
cat task1_alive.c
gcc task1_alive.c -o task1
./task1 &
ps aux | grep task1
```

**Finding:** The `&` operator allows the program to run in the background while the shell remains available. The `ps` command displays the running process. The `grep` command may also appear in the search results. After approximately 30 seconds, the program finishes normally.

**Flow diagram:** Start → Print starting message → Repeat sleep(1) 30 times → Print finishing message → Return 0 → End.

**Evidence:** [Attach screenshot showing compilation, background execution and process monitoring.]

## Task 2 — Process Identity (PID and PPID)

**Source file:** `task2_identity.c`

```bash
cat task2_identity.c
gcc task2_identity.c -o task2
./task2 &
ps -p $! -o pid,ppid,cmd
```

Run the last command immediately, in the same shell. Alternatively, use `./task2 & ps -p $! -o pid,ppid,cmd` to avoid missing the 20-second window.

**Finding:** `getpid()` returns the program's process ID, and `getppid()` returns its parent's process ID. In the shell, `$!` retrieves the PID of the most recent background process. The `ps` result verifies the program's reported IDs.

| Item | Actual result |
|---|---|
| PID | [Enter from screenshot] |
| PPID | [Enter from screenshot] |

**Flow diagram:** Start → Get PID → Get PPID → Print both IDs → Sleep 20 seconds → Return 0 → End.

**Evidence:** [Attach screenshot showing both IDs and ps verification.]

## Task 3 — Exit Codes and OS Feedback

**Source file:** `task3_exit.c`

```bash
cat task3_exit.c
gcc task3_exit.c -o task3
./task3
```

Enter `5` and press Enter. Then immediately run `echo $?`. Run `./task3` again, enter `-5`, and immediately run `echo $?` again.

| Test input | Expected message | Expected exit code |
|---|---|---:|
| 5 | Success | 0 |
| -5 | Failure | 1 |

**Finding:** A return value of 0 indicates successful execution, while a nonzero return value indicates failure or another condition. The shell variable `$?` stores the exit status of the most recent command. The program treats zero as failure as well.

**Flow diagram:** Start → Read number → Is number > 0? → Yes: print Success, return 0; No: print Failure, return 1 → End.

**Evidence:** [Attach screenshot showing both tests and exit codes.]

## Task 4 — Standard I/O Streams

**Source file:** `task4_input.c`

```bash
cat task4_input.c
gcc task4_input.c -o task4
./task4
```

Enter a short first name. The expected output is `Hello, <name>! Welcome to OS Class.`

**Finding:** `scanf()` reads from standard input (stdin), while `printf()` writes to standard output (stdout). The name is stored in a character array. The original program uses `%s` without a length limit, so a short single-word name is appropriate for the exercise.

**Flow diagram:** Keyboard (stdin) → scanf() → Store name → printf() → Terminal (stdout) → Return 0.

**Evidence:** [Attach screenshot showing the name entered and greeting.]

## Task 5 — Conditional Execution and Termination

**Source file:** `task5_control.c`

```bash
cat task5_control.c
gcc task5_control.c -o task5
./task5
```

Enter `1`, allow the five-second pause to finish, and run `echo $?`. Run `./task5` again, enter `0`, and run `echo $?` immediately.

| Test input | Expected message | Expected exit code |
|---|---|---:|
| 1 | Continuing... | 0 |
| 0 | Exiting... | 1 |

**Finding:** Conditional statements control the path taken by a program. Selecting 1 allows the program to continue and exit successfully. Selecting 0 causes the program to exit with status 1. The program also prints its PID using `getpid()`.

**Flow diagram:** Start → Display PID → Read choice → Is choice 1? → Yes: print Continuing, sleep 5 seconds, return 0; No: print Exiting, return 1 → End.

**Evidence:** [Attach screenshot showing both executions and exit codes.]

## Conclusion

The lab demonstrates how C programs interact with the Linux operating system. Background execution, PID and PPID, standard I/O and exit codes provide practical ways to monitor and control processes.

## Submission checklist

- [ ] All five named `.c` source files.
- [ ] Screenshots of terminal verification for every task.
- [ ] Theoretical concepts and flow diagrams (convert the flow sequences above into drawn flowcharts if required).
- [ ] README.md and documentation pushed to the personal GitHub repository.

**GitHub repository:** [Insert link]

**Before submitting:** Replace evidence placeholders and PID values with your actual results. The findings describe the intended behavior; confirm them against your screenshots.

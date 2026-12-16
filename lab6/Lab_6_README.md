# Lab 6 — Function, Process Creation, Execution and Synchronization

**Handout:** `OS_6_lab.pdf`

## Introduction

This lab examines process creation and synchronization in Linux. A parent process creates three child processes to perform separate additions, and waits for the children to finish before terminating. The example demonstrates process isolation, asynchronous scheduling and the use of `fork()` and `wait()`.

## Objectives

- Create child processes using `fork()`.
- Understand independent process execution and memory isolation.
- Observe the order in which child processes print their results over multiple runs.
- Synchronize parent and child processes using `wait(NULL)`.

## Task 1 — Multi-Processing and Parallel Execution

**Source file:** `process_approach.c` (Listing 1 in the handout)

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

// Simplified function: Performs a simple two-number addition
void calculate_sum(int a, int b, int id) {
    int total = a + b;
    printf("[Child Process %d] Math: %d + %d = %d\n",
           id, a, b, total);
}

int main() {
    pid_t pid1, pid2, pid3;
    printf("[Parent Process] Forking children to perform parallel calculations...\n\n");

    // Process 1: Calculates 10 + 5
    pid1 = fork();
    if (pid1 == 0) {
        calculate_sum(10, 5, 1);
        return 0;
    }

    // Process 2: Calculates 50 + 25
    pid2 = fork();
    if (pid2 == 0) {
        calculate_sum(50, 25, 2);
        return 0;
    }

    // Process 3: Calculates 100 + 200
    pid3 = fork();
    if (pid3 == 0) {
        calculate_sum(100, 200, 3);
        return 0;
    }

    // Parent waits for all three children to finish
    wait(NULL);
    wait(NULL);
    wait(NULL);

    printf("\n[Parent Process] All children finished their work. Exiting.\n");
    return 0;
}
```

### Compile and run in Kali

```bash
cat process_approach.c
gcc process_approach.c -o process_approach
./process_approach
```

### Example expected output (one possible order)

```text
[Parent Process] Forking children to perform parallel calculations...

[Child Process 1] Math: 10 + 5 = 15
[Child Process 2] Math: 50 + 25 = 75
[Child Process 3] Math: 100 + 200 = 300

[Parent Process] All children finished their work. Exiting.
```

The three arithmetic results are fixed, but the child output order is not guaranteed. The final parent message should occur after all three children terminate in a successful run.

**Evidence:** [Attach a screenshot showing source code, successful compilation and actual execution.]

## Architectural Flow Diagram

Based on Figure 1 of the handout, only the parent proceeds to the subsequent `fork()` calls. Each child calculates its sum and terminates.

```mermaid
flowchart TD
    A[Parent starts] --> B[Print starting message]
    B --> C{fork 1}
    C -->|Child| D[Child 1: 10 + 5 = 15]
    C -->|Parent| E{fork 2}
    E -->|Child| F[Child 2: 50 + 25 = 75]
    E -->|Parent| G{fork 3}
    G -->|Child| H[Child 3: 100 + 200 = 300]
    G -->|Parent| I[Wait for three children]
    D --> J[Child 1 exits]
    F --> K[Child 2 exits]
    H --> L[Child 3 exits]
    J --> M[All three child exits collected]
    K --> M
    L --> M
    I --> M
    M --> N[Print final parent message]
    N --> O[Parent exits]
```

This diagram describes successful process creation and synchronization, not a fixed chronological ordering of child execution.

## Technical Analysis and Mechanism Breakdown

| Function or statement | Purpose |
|---|---|
| `pid_t` | Data type used for process IDs. |
| `fork()` | Creates a child process. Returns 0 in the child, the child PID in the parent, and -1 on failure. |
| `calculate_sum(a, b, id)` | Receives two numbers and a child identifier, then prints their sum. |
| `return 0;` inside each child branch | Ends that child's `main()`, preventing it from reaching subsequent forks. |
| `wait(NULL)` | Waits for a child to terminate and collects its termination state without saving the exit status. |
| `<unistd.h>` | Declares `fork()` and other POSIX functions. |
| `<sys/wait.h>` | Declares `wait()` and related functions. |

### Process isolation

Each successful `fork()` creates a separate process with its own virtual address space. Linux commonly implements this using copy-on-write, allowing memory pages to be shared until a process writes to them. Each child performs its own calculation independently. Because each child returns from `main()` immediately after its calculation, it does not create additional child processes in the subsequent branches.

### Synchronization

The three `wait(NULL)` calls form a synchronization point for the parent. Assuming all three forks and waits succeed, the parent collects all three child terminations before printing its final message. `wait(NULL)` does not enforce a numerical child execution order, and any terminated child can be collected by a wait call.

## Section III — Student Observation Question

### Question 1: Output Reordering

Compile and execute `process_approach.c` multiple times. Does the completion output of Child 1, Child 2 and Child 3 always print in strict numerical order? Explain how the operating system CPU scheduler handles parallel processes asynchronously.

### Repeated execution

Run the executable at least three times in the Kali terminal (three runs are suggested; the handout only specifies multiple runs):

```bash
./process_approach
./process_approach
./process_approach
```

Record what actually appears:

| Run | Order of printed child messages | Final parent message after children? |
|---|---|---|
| 1 | [Record actual order] | [Yes/No] |
| 2 | [Record actual order] | [Yes/No] |
| 3 | [Record actual order] | [Yes/No] |

**Evidence:** [Attach screenshots of multiple executions.]

### Answer

No, the child processes are not guaranteed to print their results in strict numerical order. After each `fork()`, the child and parent may be scheduled independently. The CPU scheduler decides which runnable process executes next based on scheduling policy and available CPU resources. On multiple CPU cores, children may execute concurrently; on a single core, their execution can be interleaved. As a result, the order of printed calculations can differ between runs even though the parent creates children in numerical order. The three `wait(NULL)` calls ensure that the parent waits for the children to finish in normal successful execution, but they do not control the order in which the children print.

**Personal observation:** [State whether the order changed in your actual runs. If every run showed 1, 2, 3, report that honestly and explain that the order is still not guaranteed.]

## Conclusion

The program demonstrates that Linux can create independent child processes to perform separate tasks. The scheduling order is not guaranteed, and the parent uses `wait()` to synchronize its termination with the completion of the children. These mechanisms form a foundation for multi-process systems programming.

## Documentation checklist

- [ ] `process_approach.c` source file.
- [ ] Screenshot of successful compilation.
- [ ] Screenshots showing multiple executions.
- [ ] Recorded child output orders and technical answer to the observation question.
- [ ] Explanation of `fork()`, process isolation and `wait()`.
- [ ] Flow diagram and conclusion (recommended supporting documentation).

**Notes:** The code follows the supplied example and assumes successful `fork()` and `wait()` calls; robust production code should handle their errors. The sample output assumes execution in an interactive terminal, where the initial message is normally flushed before the forks; redirected output may duplicate buffered text. The handout's introduction and conclusion also mention image substitution, signals and manual termination, but the supplied implementation and observation question do not specify practical exercises for these operations. No unperformed experiments or actual output orders have been claimed here.

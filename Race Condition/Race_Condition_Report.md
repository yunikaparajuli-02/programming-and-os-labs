# Race Condition

## Introduction

A race condition occurs when multiple threads access and modify shared data at the same time without proper synchronization. The final result depends on the timing and execution order of the threads.

## Objectives

- To understand how race conditions occur.
- To observe how multiple threads access shared variables.
- To understand the difference between processes and threads.

## Question 1: The Bank Account Race Condition

**Write a C program that simulates a shared bank account with two threads.**

One thread deposits 10 into the account 100,000 times and another thread withdraws 10 from the account 100,000 times. The initial bank balance is 1000.

**Code (bank_race.c):**

```c
#include <stdio.h>
#include <pthread.h>

int bank_balance = 1000;

// Thread A: Depositor
void *deposit(void *arg)
{
    for (int i = 0; i < 100000; i++)
    {
        bank_balance += 10;
    }

    return NULL;
}

// Thread B: Withdrawer
void *withdraw(void *arg)
{
    for (int i = 0; i < 100000; i++)
    {
        bank_balance -= 10;
    }

    return NULL;
}

int main()
{
    pthread_t threadA, threadB;

    // Create two threads
    pthread_create(&threadA, NULL, deposit, NULL);
    pthread_create(&threadB, NULL, withdraw, NULL);

    // Wait for both threads
    pthread_join(threadA, NULL);
    pthread_join(threadB, NULL);

    // Display final balance
    printf("Initial Bank Balance: 1000\n");
    printf("Final Bank Balance: %d\n", bank_balance);

    return 0;
}
```

**Compile and run:**

```bash
gcc bank_race.c -o bank_race -pthread
./bank_race
```

**Sample Output (from the practical report):**

```text
Initial Bank Balance: 1000
Final Bank Balance: -805040
```

**Observation:**

> The expected final bank balance is 1000 because the total deposit and withdrawal amounts are equal. However, both threads access and modify the same variable without synchronization. Some updates may be lost, so the final balance can be incorrect and may differ each time the program runs.

## Question 2: The Shared Log Buffer Corruption

**Write a C program that simulates three threads writing to a shared log buffer.**

Each thread writes its ID into the shared character array five times and increases the shared log index after each write.

**Code (log_race.c):**

```c
#include <stdio.h>
#include <pthread.h>

char log_buffer[50];
int log_index = 0;

// Thread function
void *write_log(void *arg)
{
    char thread_id = *(char *)arg;

    for (int i = 0; i < 5; i++)
    {
        log_buffer[log_index] = thread_id;
        log_index++;
    }

    return NULL;
}

int main()
{
    pthread_t thread1, thread2, thread3;

    char id1 = '1';
    char id2 = '2';
    char id3 = '3';

    // Create three threads
    pthread_create(&thread1, NULL, write_log, &id1);
    pthread_create(&thread2, NULL, write_log, &id2);
    pthread_create(&thread3, NULL, write_log, &id3);

    // Wait for all threads
    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);
    pthread_join(thread3, NULL);

    // Display final results
    printf("Final Log Buffer: %s\n", log_buffer);
    printf("Final Log Index: %d\n", log_index);

    return 0;
}
```

**Compile and run:**

```bash
gcc log_race.c -o log_race -pthread
./log_race
```

**Sample Output (from the practical report):**

```text
Final Log Buffer: 111112222233333
Final Log Index: 15
```

**Observation:**

> The three threads write five characters each into the shared log buffer. The expected final index is 15, which was obtained in the sample output. However, simultaneous access to the shared index may cause characters to be overwritten or missed. A correct result in one run does not mean the race condition is removed.

## Discussion Questions

**Based on Lecture 13's definition of threads sharing the data section, why would the race conditions in Question 1 and Question 2 not occur if `fork()` were used instead of `pthread_create()`? Refer to the memory isolation properties described in Lecture 9.**

> **Ans:** Threads of the same process share the code section, data section and OS resources. When `pthread_create()` is used, multiple threads can access the same global variables, such as `bank_balance` and `log_buffer`. This can cause a race condition when threads modify the same data at the same time. In contrast, `fork()` creates a separate process with its own virtual address space. Unless shared memory is explicitly used, changes made to global variables in one process do not affect the other process.

**The non-atomic operation `bank_balance++` consists of three CPU steps. What are these steps, and how does a context switch between them cause a mathematical error? How does this relate to thread registers?**

> **Ans:** The three CPU steps are:
>
> 1. Read: Load the current value of `bank_balance` from memory into a register.
> 2. Modify: Increase the value in the register by 1.
> 3. Write: Store the updated value back into memory.
>
> For example, Thread A reads the balance as 1000. Before it stores the updated value, Thread B also reads 1000. Both threads increase the value to 1001 and store it back. As a result, one update is lost.
>
> Threads share the same memory, but each thread has its own register state. During a context switch, the operating system saves and restores that state. This allows two threads to work with the same old value and produce an incorrect result.

## Learning Outcomes

- Understanding race conditions in multithreaded programs.
- Creating threads using POSIX threads in C.
- Observing how unsynchronized access can cause incorrect results.
- Understanding the difference between `fork()` and `pthread_create()`.

## Conclusion

Race conditions can occur when multiple threads access and modify shared data without synchronization. The bank account and log buffer programs demonstrate the importance of synchronization in preventing lost updates and incorrect results.

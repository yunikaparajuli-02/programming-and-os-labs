# Mutex and Semaphore

## Introduction

A race condition occurs when multiple threads access and modify the same data without proper synchronization. Mutexes and semaphores are synchronization tools used to protect shared data and control access to shared resources.

## Objectives

- To understand thread synchronization.
- To understand how mutexes prevent race conditions.
- To understand how semaphores control access to shared resources.
- To understand the difference between mutexes and semaphores.

## Scenario 1: Securing Critical Sections with Mutexes

**Modify the bank account race condition program using a mutex.**

The bank balance is initially set to 1000. Two threads deposit and withdraw 10, 100,000 times each. A mutex is used to lock the critical section before changing the balance and unlock it after the operation.

**Code (bank_mutex.c):**

```c
#include <stdio.h>
#include <pthread.h>

int bank_balance = 1000;
pthread_mutex_t account_lock;

void *depositor(void *arg)
{
    for (int i = 0; i < 100000; i++)
    {
        pthread_mutex_lock(&account_lock);
        bank_balance += 10;
        pthread_mutex_unlock(&account_lock);
    }

    return NULL;
}

void *withdrawer(void *arg)
{
    for (int i = 0; i < 100000; i++)
    {
        pthread_mutex_lock(&account_lock);
        bank_balance -= 10;
        pthread_mutex_unlock(&account_lock);
    }

    return NULL;
}

int main()
{
    pthread_t t1, t2;

    pthread_mutex_init(&account_lock, NULL);

    pthread_create(&t1, NULL, depositor, NULL);
    pthread_create(&t2, NULL, withdrawer, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    printf("Final Bank Balance: %d\n", bank_balance);

    pthread_mutex_destroy(&account_lock);

    return 0;
}
```

**Compile and run:**

```bash
gcc bank_mutex.c -o bank_mutex -pthread
./bank_mutex
```

**Sample Output (from the practical report):**

```text
Final Bank Balance: 1000
```

**Observation:**

> The final bank balance is 1000 as expected. The mutex allows only one thread to change the balance at a time, so no updates are lost.

## Scenario 2: Resource Limiting with Semaphores

**Write a C program that allows only three database connections at a time.**

Five threads attempt to access the database. The semaphore is initialized with a value of 3 to allow a maximum of three threads to access the database at once.

**Code (semaphore.c):**

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>
#include <unistd.h>

sem_t db_pool;

void *db_client(void *arg)
{
    int id = *(int *)arg;

    sem_wait(&db_pool);

    printf("Thread %d acquired DB connection.\n", id);
    sleep(2);

    printf("Thread %d releasing DB connection.\n", id);
    sem_post(&db_pool);

    return NULL;
}

int main()
{
    sem_init(&db_pool, 0, 3);

    pthread_t threads[5];
    int ids[5] = {1, 2, 3, 4, 5};

    for (int i = 0; i < 5; i++)
    {
        pthread_create(&threads[i], NULL, db_client, &ids[i]);
    }

    for (int i = 0; i < 5; i++)
    {
        pthread_join(threads[i], NULL);
    }

    sem_destroy(&db_pool);

    return 0;
}
```

**Compile and run:**

```bash
gcc semaphore.c -o semaphore -pthread
./semaphore
```

**Sample Output (from the practical report):**

```text
Thread 1 acquired DB connection.
Thread 2 acquired DB connection.
Thread 3 acquired DB connection.
Thread 3 releasing DB connection.
Thread 4 acquired DB connection.
Thread 1 releasing DB connection.
Thread 2 releasing DB connection.
Thread 5 acquired DB connection.
Thread 5 releasing DB connection.
Thread 4 releasing DB connection.
```

**Observation:**

> Threads 1, 2 and 3 received connections first in the sample output. Threads 4 and 5 waited until connections were released. Only three threads could access the database at a time because the semaphore was set to 3. The order of the threads may vary depending on the scheduler.

## Discussion Questions

**In Scenario 1, what would happen if Thread A calls `pthread_mutex_lock()` but crashes before calling `pthread_mutex_unlock()`? How does this relate to the concept of a deadlock?**

> **Ans:** If Thread A stops without unlocking a normal mutex while the process continues running, the mutex remains locked. Other threads trying to acquire the mutex may wait indefinitely. This can result in a deadlock-like situation. If the whole process crashes, the program stops instead.

**Lecture 13 distinguishes between concurrency (time-slicing) and parallelism (simultaneous execution). Does adding a mutex to a program increase or decrease its ability to run in parallel? Explain the effect on CPU utilization.**

> **Ans:** Adding a mutex decreases parallelism inside the critical section because only one thread can enter at a time. Waiting threads may reduce CPU utilization if there is no other work to perform. Threads can still run in parallel outside the critical section.

**What is the fundamental difference between a mutex and a semaphore? If the semaphore in Scenario 2 were replaced with a mutex, how would the behaviour of the five database threads change?**

> **Ans:** A mutex allows only one thread to enter a critical section at a time. Normally, only the thread that locks the mutex should unlock it. A counting semaphore allows multiple threads to access a resource based on its initial value. In this program, the semaphore allows three threads to access the database at once. A mutex would allow only one thread to access the database while the other four wait for their turns.

## Learning Outcomes

- Understanding how mutexes protect shared data.
- Understanding how locking and unlocking prevent race conditions.
- Using semaphores to limit access to shared resources.
- Understanding the difference between mutexes and semaphores.

## Conclusion

Mutexes and semaphores help manage threads safely. The mutex protects the bank balance and ensures the correct final value, while the semaphore limits the number of simultaneous database connections to three.

# Mutex (Mutual Exclusion) in Cybersecurity

## 1. Definition

**Mutex (Mutual Exclusion):** A synchronization mechanism that acts as a gatekeeper to a section of code, allowing only one thread at a time to access a shared resource or execute a protected section of code.

**Main purpose:** To prevent race conditions and protect shared data from unexpected modifications.

## 2. How Does a Mutex Work?

Imagine two threads trying to access the same bank account balance.

Without a mutex:

- Thread A reads the balance.
- Thread B reads the balance at almost the same time.
- Both attempt to modify the balance.
- The final result may be incorrect.

With a mutex:

1. Thread A requests the mutex.
2. Thread A locks the mutex and accesses the shared resource.
3. Thread B tries to access the resource but must wait.
4. Thread A finishes and unlocks the mutex.
5. Thread B acquires the mutex and accesses the resource.

## 3. Important Mutex Terms

| Term             | Explanation                                                                            |
| ---------------- | -------------------------------------------------------------------------------------- |
| Lock             | Prevents other threads from entering the protected section.                            |
| Unlock           | Releases the mutex so another thread can access the resource.                          |
| Critical Section | Part of the code that accesses shared resources.                                       |
| Shared Resource  | Data or resources accessed by multiple threads.                                        |
| Deadlock         | A situation where threads wait indefinitely for resources or locks held by each other. |

## 4. Example of Mutex in C

```c
#include <stdio.h>
#include <pthread.h>

pthread_mutex_t lock;

int balance = 1000;

void *withdraw(void *arg) {

    pthread_mutex_lock(&lock);

    balance -= 200;

    printf("Balance: %d\n", balance);

    pthread_mutex_unlock(&lock);

    return NULL;
}

int main() {

    pthread_t t1, t2;

    pthread_mutex_init(&lock, NULL);

    pthread_create(&t1, NULL, withdraw, NULL);
    pthread_create(&t2, NULL, withdraw, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    pthread_mutex_destroy(&lock);

    return 0;
}
```

### Important Functions

| Function                  | Meaning                |
| ------------------------- | ---------------------- |
| `pthread_mutex_init()`    | Initializes the mutex. |
| `pthread_mutex_lock()`    | Locks the mutex.       |
| `pthread_mutex_unlock()`  | Unlocks the mutex.     |
| `pthread_mutex_destroy()` | Destroys the mutex.    |

## 5. Mutex vs Semaphore

| Feature   | Mutex                   | Semaphore                            |
| --------- | ----------------------- | ------------------------------------ |
| Purpose   | Mutual exclusion        | Controls access to resources         |
| Access    | One owner at a time     | Depends on semaphore count           |
| Ownership | Has ownership semantics | No mutex-style ownership requirement |
| Main use  | Protect shared data     | Control access to multiple resources |

## 6. Mutex and Race Conditions

A mutex helps prevent race conditions by ensuring that multiple threads do not modify the same protected resource simultaneously.

**Without Mutex:**

- Multiple threads access shared data.
- Operations may interfere with each other.
- Unexpected results may occur.

**With Mutex:**

- One thread locks the mutex.
- Other threads must wait.
- The first thread finishes its operation and unlocks the mutex.
- Another thread can access the shared resource.

**Important:** A mutex only protects resources when all relevant threads follow the same locking rules. It does not automatically prevent every race condition.

## 7. Key Takeaways

- Mutex stands for Mutual Exclusion.
- It is a synchronization mechanism.
- It allows only one thread at a time to access a protected resource.
- It helps prevent race conditions.
- It protects shared data from unexpected modifications.
- Incorrect mutex usage can cause deadlocks.

**Remember:**

- Mutex = Mutual Exclusion.
- Lock = Acquire the mutex.
- Unlock = Release the mutex.
- Critical Section = Protected section of code.
- Shared Resource = Data accessed by multiple threads.
- Deadlock = Threads waiting indefinitely for resources or locks.

# Threads 
1. In a single core CPU, Threads can give illusion of multitasking even when CPU is only executing one thread. 
2. Each thread gets a slice of time on the CPU and then gets switched out either because it initiates a task which requires waiting and not utilising the CPU or it completes its time slot on the CPU.

### Pros of Threads 
1. Higher Throughput 
2. Responsive Application that gives illusion of multi-tasking 
3. Efficient utilisation of resources 

### Cons of Threads 
1. Very hard to find bugs
2. Higher cost of maintenance 
3. Might slow down in some scenarios as coordination among threads comes at cost


# Program vs Process vs Thread
### Program
A program is a set of instructions and associated data that resides on the disk and is loaded by the operating system to perform some task. An executable file or a python script file are examples of programs. In order to run a program, the operating system's kernel is first asked to create a new process, which is an environment in which a program executes.

### Process
A process is a program in execution. A process is an execution environment that consists of instructions, user-data, and system-data segments, as well as lots of other resources such as CPU, memory, address- space, disk and network I/O acquired at runtime. A program can have several copies of it running at the same time but a process necessarily belongs to only one program.

### Threads
Thread is the smallest unit of execution in a process. A thread simply executes instructions serially. A process can have multiple threads running as part of it. Usually, there would be some state associated with the process that is shared among all the threads and in turn each thread would have some state private to itself.

![Process&Thread](https://github.com/Jagrit29/lowlevel/blob/main/images/Process%26Thread.png)

### Challenges with Threads
Now as threads within a process can share global variables among themselves, That's where synchronisation and coordination comes into picture. The synchronisation needs to be perfect so that we doesn't get unwanted results. 

# Concurrency vs Parallelism 

### Concurrency 
Managing multiple tasks at once. In concurrent systems, the goal is to maximize throughput and minimize latency. For example, a browser running on a single core machine has to be responsive to user clicks but also be able to render HTML on screen as quickly as possible. Concurrent systems achieve lower latency and higher throughput when programs running on the system require frequent network or disk I/O.

### Parallelism 
Executing multiple tasks at once. In parallel systems the emphasis is on increasing throughput and optimizing usage of hardware resources. The goal is to extract out as much computation speedup as possible. Example problems include matrix multiplication, 3D rendering, data analysis, and particle simulation.

![Concurrency&Parallelism](https://github.com/Jagrit29/lowlevel/blob/main/images/Concurrency%26Parallelism.png)


# Cooperative Multitasking vs Preemptive Multitasking
A system can achieve concurrency by employing one of the following multitasking models:
* Preemptive Multitasking 
* Cooperative Multitasking

### Preemptive Multitasking
In preemptive multitasking, the operating system preempts a program to allow another waiting task to run on the CPU. Programs or threads can't decide how long for or when they can use the CPU. The operating system’s scheduler decides which thread or program gets to use the CPU next and for how much time. Furthermore, scheduling of programs or threads on the CPU isn’t predictable. A thread or program once taken off of the CPU by the scheduler can't determine when it will get on the CPU next. As a consequence, if a malicious program initiates an infinite loop, it only hurts itself without affecting other programs or threads. Lastly, the programmer isn't burdened to decide when to give up control back to the CPU in code.

### Cooperative Multitasking
Cooperative Multitasking involves well-behaved programs to voluntarily give up control back to the scheduler so that another program can run. A program or thread may give up control after a period of time has expired or if it becomes idle or logically blocked. The operating system’s scheduler has no say in how long a program or thread runs for. A malicious program can bring the entire system to a halt by busy waiting or running an infinite loop and not giving up control. The process scheduler for an operating system implementing cooperative multitasking is called a cooperative scheduler. As the name implies, the participating programs or threads are required to cooperate to make the scheduling scheme work.

Early versions of both Windows and Mac OS used cooperative multitasking. Later on preemptive multitasking was introduced in Windows NT 3.1 and in Mac OS X. However, preemptive multitasking has always been a core feature of Unix based systems.

# Synchronous vs Asynchronous
### Synchronous 
Synchronous execution refers to line-by-line execution of code. If a function is invoked, the program execution waits until the function call is completed. Synchronous execution blocks at each method call before proceeding to the next line of code. A program executes in the same sequence as the code in the source code file. Synchronous execution is synonymous to serial execution.

### Asynchronous 
Asynchronous (or async) execution refers to execution that doesn't block when invoking subroutines. Or if you prefer the more fancy Wikipedia definition: Asynchronous programming is a means of parallel programming in which a unit of work runs separately from the main application thread and notifies the calling thread of its completion, failure or progress. An asynchronous program doesn’t wait for a task to complete and can move on to the next task.

Another pattern to implement async programming is to pass a callback function to the asynchronous function call which is invoked with the results when the asynchronous function is done processing.

# I/O Bound vs CPU Bound
We write programs to solve problems. Programs utilise various resources of the computer systems on which they run. For instance a program running on your machine will broadly require:
* CPU Time
* Memory
* Networking Resources
* Disk Storage

Depending on what a program does, it can require heavier use of one or more resources. For instance, a program that loads gigabytes of data from storage into main memory would hog the main memory of the machine it runs on. Another can be writing several gigabytes to permanent storage, requiring abnormally high disk i/o.

### CPU Bound
Programs which are compute-intensive i.e. program execution requires very high utilisation of the CPU (close to 100%) are called CPU bound programs. Such programs primarily depend on improving CPU speed to decrease program completion time. This could include programs such as
data crunching, image processing, matrix multiplication etc.

Multithreaded programs can improve performance in cases where the problem lends itself to being divided into smaller pieces that different threads can work on independently. This may not always be true though.

### I/O Bound
I/O bound programs are the opposite of CPU bound programs. Such programs spend most of their time waiting for input or output operations to complete while the CPU sits idle. I/O operations can consist of operations that write or read from main memory or network interfaces. Because the CPU and main memory are physically separate a data bus exists between the two to transfer bits to and fro. Similarly, data needs to be moved between network interfaces and CPU/memory. Even though the physical distances are tiny, the time taken to move the data across is big enough for several thousand CPU cycles to go waste. This is why I/O bound programs would show relatively lower CPU utilisation than CPU bound programs.

Both types of programs can benefit from concurrent architectures. If a program is CPU bound we can increase the number of processors and structure our program to spawn multiple threads that individually run on a dedicated or shared CPU. For I/O bound programs, it makes sense to have a thread give up CPU control if it is waiting for an I/O operation to complete so that another thread can get scheduled on the CPU and utilize CPU cycles

# ThroughPut vs Latency 
### ThroughPut 
Throughput is defined as the rate of doing work or how much work gets done per unit of time. If you are an Instagram user, you could define throughput as the number of images your phone or browser downloads per unit of time.

### Latency 
Latency is defined as the time required to complete a task or produce a result. Latency is also referred to as response time. Time taken by instagram to download single image.

If a multithreaded system is implemented properly, Throughput increases and Latency decrease which makes the system efficient. 


# Critical Sections & Race Conditions 
### Critical Section 
Critical section is any piece of code that has the possibility of being executed concurrently by more than one thread of the application and exposes any shared data or resources used by the application for access.

### Race Condition 
Race conditions happen when threads run through critical sections without thread synchronisation. The threads "race" through the critical section to write or read shared resources and depending on the order in which threads finish the "race", the program output changes.

In a race condition, threads access shared resources or program variables that might be worked on by other threads at the same time causing the application data to be inconsistent.

![Race Condition](https://github.com/Jagrit29/lowlevel/blob/main/images/RaceCondition.png)


# Deadlocks, Liveness & Reentrant Locks
Logical mistakes/misconception/follies committed in multithreaded code, while trying to avoid race conditions and guarding critical sections, can lead to a host of subtle and hard to find bugs and side-effects. Some of these incorrect usage patterns have their names and are discussed below.

### Deadlocks 
Deadlocks occur when two or more threads aren't able to make any progress because the resource required by the first thread is held by the second and the resource required by the second thread is held by the first.

### Liveness 
Ability of a program or an application to execute in a timely manner is called liveness. If a program experiences a deadlock then it's not exhibiting liveness.

### Live-Lock 
A livelock occurs when threads keep changing states in response to each other without making progress.The best analogy is to think of two persons trying to cross each other in a hallway. John moves to the left to let Arun pass, and Arun moves to his right to let John pass. Both block each other now. John sees he's blocking Arun again and moves to his right and Arun moves to his left seeing he's blocking John. They never cross each other and keep blocking each other. This scenario is an example of a livelock. A process seems to be running and not deadlocked but in reality, isn't making any progress.

### Starvation 
Other than a deadlock, an application thread can also experience starvation, when it never gets CPU time or access to shared resources. Other greedy threads continuously hog shared system resources not letting the starving thread make any progress.

# Re-entrant Lock 
A Reentrant Lock in Java is a lock that can be acquired multiple times by the same thread without causing any issues (like deadlock). This is different from a regular lock, which a thread can acquire only once, and it must release the lock before it can acquire it again.

### Why is it called "Reentrant"?
It's called reentrant because a thread that already holds the lock can re-enter it. For example, if you have a method that locks something, and that method calls another method that also tries to lock the same thing, it won't cause a deadlock. The thread will just "re-acquire" the lock without any problem.

# Mutex vs Semaphore

### Mutex 
Mutex as the name hints implies mutual exclusion. A mutex is used to guard shared data such as a linked-list, an array or any primitive type. A mutex allows only a **single thread** to access a resource or critical section.

* It’s essentially a binary lock—only one thread can hold it. If a thread holds the mutex, other threads attempting to lock it will be blocked until the mutex is unlocked.

* Mutex guarantees the shared state isn't corrupted when competing threads work on it.

![Mutex](https://github.com/Jagrit29/lowlevel/blob/main/images/Mutex.png)

### Semaphore
Semaphore, on the other hand, is used for limiting access to a collection of resources. Think of semaphore as having a limited number of permits to give out. A typical example would be a pool of database connections that can be handed out
to requesting threads. Say there are ten available connections but 50 requesting threads. In such a scenario, a semaphore can only give out ten permits or connections at any given point in time.

Controls how many threads can access a resource at the same time, depending on its counter.

### Signalling with Semaphores 
Another distinction between a semaphore and a mutex is that semaphores can be used for signaling amongst threads, for example in case of the classical producer/consumer problem the producer thread can signal the consumer thread by incrementing the semaphore count to indicate to the consumer thread to consume the freshly produced item. A mutex in contrast only guards access to shared data among competing threads by forcing threads to serialize their access to critical sections and shared data-structures.

![Semaphore](https://github.com/Jagrit29/lowlevel/blob/main/images/Semaphore.png)

### Differences 
1. Mutex is owned by a thread, whereas a semaphore has no concept of ownership.
2. Mutex if locked, must necessarily be unlocked by the same thread. A semaphore can be acted upon by different threads. This is true even if the semaphore has a permit of one


# Monitor 
A monitor is essentially an extension of a mutex, providing not only mutual exclusion but also the ability to coordinate between threads using condition variables.

A monitor is a higher-level synchronization construct that combines a mutex (for mutual exclusion) with condition variables (for waiting and signaling). It’s an abstraction used to simplify thread synchronization by ensuring that:
1. Only one thread can execute a method or access a block of code (mutual exclusion).
2. Threads can wait for certain conditions to be true before continuing execution (condition variables).

### How Monitors Work:
* Mutual Exclusion: The monitor ensures that only one thread can execute code inside the monitor at any time, ensuring thread-safe access to shared resources.
* Condition Variables: Inside the monitor, threads can wait for certain conditions to become true using condition variables (like wait() and signal()), allowing them to pause until other threads signal that they can proceed.

### Why Monitors Are Useful:
* They simplify thread synchronization by bundling mutual exclusion and condition handling together.
* Instead of manually handling locks and condition variables separately, a monitor ensures that shared resources are accessed safely and that threads can wait for and signal each other when needed.

### Amazing Explanation 
After the above discussion, we can now realize that a monitor is made up of a mutex and one or more condition variables. A single monitor can have multiple condition variables but not vice versa. Theoretically, another way to think about a monitor is to consider it as an entity having two queues or sets where threads can be placed. One is the entry set and the other is the wait set. When a thread A enters a monitor it is placed into the entry set. If no other thread owns the monitor, which is equivalent of saying no thread is actively executing within the monitor section, then thread A will acquire the monitor and is said to own it too. Thread A will continue to execute within the monitor section till it exits the monitor or calls wait() on an associated condition variable and be placed into the wait set. While thread A owns the monitor no other thread will be able to execute any of the critical sections protected by the monitor. New threads requesting ownership of the monitor get placed into the entry set.


Continuing with our hypothetical example, say another thread B comes along and gets placed in the entry set, while thread A sits in the wait set. Since no other thread owns the monitor, thread B successfully acquires the monitor and continues execution. If thread B exits the monitor section without calling notify() on the condition variable, then thread A will remain waiting in the wait set. Thread B can also invoke wait() and be placed in the wait set along with thread A. This then would require a third thread to come along and call notify() on the condition variable on which both threads A and B are waiting. Note that only a single thread will be able to own the monitor at any given point in time and will have exclusive access to data structures or critical sections protected by the monitor.


Practically, in Java each object is a monitor and implicitly has a lock and is a condition variable too. You can think of a monitor as a mutex with a wait set. Monitors allow threads to exercise mutual exclusion as well as cooperation by allowing them to wait and signal on conditions

### Java's Monitor 
In Java every object is a condition variable and has an associated lock that is hidden from the developer. Each java object exposes wait() and
notify() methods.
Before we execute wait() on a java object we need to lock its hidden mutex. That is done implicitly through the synchronized keyword. If you attempt to call wait() or notify() outside of a synchronized block, an
IllegalMonitorStateException would occur.

### Hoare vs Mesa Monitors 

### Mesa 
In Mesa monitors - Mesa being a language developed by Xerox researchers in the 1970s - it is possible that the time gap between thread B
thread A, wakes up and reacquires the mutex, the predicate is changed back to false by another thread different than the signaler and the awoken threads! The woken up thread competes with other threads to acquire the mutex once the signaling thread B empties the monitor. On signaling, thread B doesn't give up the monitor just yet; rather it continues to own the monitor until it exits the monitor section. This is why we use while to make sure we check it again

### Hoare
Hoare being one of the original inventor of monitors - the signaling thread B yields the monitor to the woken up thread A and thread A enters the monitor, while thread B sits out. This guarantees that the predicate will not have changed and instead of checking for the predicate in a while loop an if-clause would suffice. The woken-up/released thread A immediately starts execution when the signaling thread B signals that the predicate has changed


# Semaphore vs Monitor 
A monitor and a semaphore are interchangeable and theoretically, one can be constructed out of the other or one can be reduced to the other. However, monitors take care of atomically(automatically) acquiring the necessary locks whereas, with semaphores, the onus of appropriately acquiring and releasing locks is on the developer, which can be error-prone.

# Amdahl's Law 
Amdahl's Law helps you understand the maximum speedup you can achieve by parallelizing a task. It shows that:

* Speedup is limited: If part of a task can’t be parallelized, there’s a limit to how much faster you can make the whole task, no matter how many processors you use.
* Parallelizing helps: The more you can parallelize, the more you speed up the task, but you’ll never be able to make it infinitely fast if some part remains sequential.

In simple terms: Parallel processing is useful, but you can't speed up everything indefinitely if some of it still needs to be done one step at a time.

# Thread Safety & Synchronised 

### Thread Safe 
A class and its public APIs are labelled as thread safe if multiple threads can consume the exposed APIs without causing race conditions or state corruption for the class. Note that composition of two or more thread-safe classes doesn't guarantee the resulting type to be thread-safe.

### Synchronized 
Java’s most fundamental construct for thread synchronization is the synchronized keyword. It can be used to restrict access to critical sections one thread at a time.

Each object in Java has an entity associated with it called the "monitor lock" or just monitor. Think of it as an exclusive lock. Once a thread gets hold of the monitor of an object, it has exclusive access to all the methods marked as synchronized. No other thread will be allowed to invoke a method on the object that is marked as synchronized and will block, till the first thread releases the monitor which is equivalent of the first thread exiting the synchronized method.

For static methods, the monitor will be the class object, which is distinct from the monitor of each instance of the same class.

``` java
class Employee {
    // shared variable
    private String name;

    // method is synchronize on 'this' object
    public synchronized void setName(String name) {
        this.name = name;
    }

    // also synchronized on the same object
    public synchronized void resetName() {
        this.name = "";
    }

    // equivalent of adding synchronized in method
    // definition
    public String getName() {
        synchronized (this) {
            return this.name;
     } 
    }
}
```

Marking all the methods of a class synchronized in order to make it thread-safe may reduce throughput. As a naive example, consider a class with two completely independent properties accessed by getter methods. Both the getters synchronize on the same object, and while one is being invoked, the other would be blocked because of synchronization on the same object. The solution is to lock at a finer granularity, possibly use two different locks for each property so that both can be accessed in parallel.

# Wait & Notify & NotifyAll



### 1. `wait()`
   - **Purpose**: Causes the current thread to release the monitor and wait until another thread calls `notify()` or `notifyAll()` on the same object.
   - **Usage**: Typically used when a thread needs to wait for some condition to be met before it can continue execution.
   - **Conditions**: Must be called from within a synchronized block or method. Otherwise, it throws `IllegalMonitorStateException`.

   ```java
   synchronized (lock) {
       while (conditionNotMet) {
           lock.wait(); // Releases lock and waits
       }
       // Continue execution once notified
   }```

### 2. notify()
- **Purpose**: Wakes up one of the threads that are waiting on the object’s monitor (i.e., that have called `wait()` on the same object).
- **Usage**: Used to signal a waiting thread that a condition has changed and it may proceed.
- **Behavior**: Only one waiting thread is awakened. Which thread gets awakened is not guaranteed. If multiple threads are waiting, the choice of which thread to wake up is non-deterministic.

```java
synchronized (lock) {
    // Update the condition
    lock.notify(); // Wakes up one waiting thread
}```

### 3. `notifyAll()` 

  `notifyAll()`
- **Purpose**: Wakes up all threads that are waiting on the object’s monitor (i.e., those that have called `wait()` on the same object).
- **Usage**: Use when a condition has changed in such a way that all waiting threads need to recheck the condition and possibly proceed.
- **Behavior**: All waiting threads are awakened and must each acquire the lock before continuing. This ensures that all threads have a chance to re-evaluate the condition and proceed accordingly. Note that even though all threads are awakened, they still need to acquire the monitor before they can continue execution.

#### Example:
```java
synchronized (lock) {
    // Update the condition
    lock.notifyAll(); // Wakes up all waiting threads
}```


# Interrupting Threads
The thread class exposes the interrupt() method which can be used to interrupt a thread that is blocked in a sleep() or wait() call or something else 

```java
Thread worker = new Thread(() -> {
    try {
        while (!Thread.currentThread().isInterrupted()) {
            System.out.println("Working...");
            Thread.sleep(1000);
        }
    } catch (InterruptedException e) {
        System.out.println("Interrupted");
    }
});
worker.start();
Thread.sleep(3000);
worker.interrupt(); // Interrupt the thread
```

# Volatile 

In Java, the volatile keyword ensures that changes to a variable are visible to all threads immediately.
* Purpose: Ensures that all threads see the most recent value of a variable.
* Usage: Apply volatile to variables that are shared between threads.

```private volatile boolean flag = false;```





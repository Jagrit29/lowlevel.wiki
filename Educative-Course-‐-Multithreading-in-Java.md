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
### Concurrency - managing multiple tasks at once 
### Parallelism - executing multiple tasks at once 

![Concurrency&Parallelism](https://github.com/Jagrit29/lowlevel/blob/main/images/Concurrency%26Parallelism.png)



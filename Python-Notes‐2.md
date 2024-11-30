# GIL

[Python Wiki](https://wiki.python.org/moin/GlobalInterpreterLock)
> In CPython, the global interpreter lock, or GIL, is a mutex that protects access to Python objects, preventing multiple threads from executing Python bytecodes at once. The GIL prevents race conditions and ensures thread safety.

The Global Interpreter Lock (GIL) is a mechanism in Python that allows only one thread to execute at a time in the interpreter. This lock is essential for memory safety in multi-threaded Python programs. However, it limits the effectiveness of [multithreading(https://www.scaler.com/topics/multithreading-in-Python/), especially in CPU-intensive tasks, as it prevents multiple threads from running in parallel on multiple cores. Understanding GIL is vital for Python developers, particularly in performance optimization and application architecture. Despite its limitations, GIL ensures simplicity and ease of use in Python's thread management, balancing performance with programming convenience.

## Why Python Developers Use GIL?
**What Problem did the GIL Solve?**
The Global Interpreter Lock (GIL) in Python addresses a critical issue in concurrent programming, a race condition. A race condition occurs when multiple threads simultaneously access and modify shared data, leading to unpredictable and incorrect outcomes.

Consider a shared variable n:
```python
n = 5
```
Suppose two threads, T1 and T2, modify n as follows:
```python
# T1
n = n + 20

# T2
n = n * 10
```
The final value of n depends on the execution order of T1 and T2. For instance, if T1 executes before T2, the result differs from if T2 goes first. In the worst case, if both threads access n simultaneously, both might read n as 5, leading to inconsistent modifications.

GIL prevents this by ensuring that only one thread runs at a time, making Python's thread management simpler and safer. However, this comes at the cost of reduced efficiency in multi-core systems, as threads cannot run in parallel, limiting the utilization of multiple processors.

## Why GIL is Chosen as the Solution?
The Global Interpreter Lock (GIL) in Python was chosen as a solution primarily for its simplicity and effectiveness in thread-safe memory management. Many Python libraries are built using C or C++ at the backend, where managing concurrent access to memory is crucial. GIL provides an efficient way to ensure thread safety, allowing only one thread to execute at a time, thereby avoiding complex lock management and potential deadlock scenarios.

Moreover, implementing GIL is straightforward and easily integrated with Python's design. While it does slow down multi-threaded programs by preventing true parallel execution on multi-core processors, GIL significantly boosts the performance of single-threaded programs. This is because it requires managing only one lock, reducing the overhead associated with multiple-thread synchronization. Thus, GIL balances between ease of implementation and maintaining performance efficiency in various Python applications.

## The Impact on Multi-Threaded Python Programs
The presence of the Global Interpreter Lock (GIL) in Python significantly influences the performance of multi-threaded programs, which can be broadly categorized as CPU-bound or I/O-bound.

- **CPU Bound**: These programs, such as image processing or complex mathematical computations, push the CPU to its limits. They do not heavily rely on I/O operations.

- **I/O Bound**: These involve significant I/O operations, like file or network access, often waiting for external input/output.

For I/O-bound programs, the GIL's impact is minimal. This is because the lock is released while a thread waits for I/O, allowing other threads to execute.

However, the scenario is different for CPU-bound programs. This is illustrated with the following examples:

### Single-Threaded Program:
```python
# Execution time calculation for a single-threaded Python program

import time

def calculateSum(n):
    sum = 0
    for i in range(n):
        sum += i 

n = 100000000
startTime = time.time()
calculateSum(n)
endTime = time.time()

print("Time taken in single thread = ", endTime - startTime)
```
```
Output:

Time taken in single thread = 3.406636953353882
```

### Multi-Threaded Program:
```python
# Execution time calculation for a multi-threaded Python program

import time
from threading import Thread

def calculateSum(n):
    sum = 0
    for i in range(n):
        sum += i 

n = 100000000
T1 = Thread(target=calculateSum, args=(n//2,))
T2 = Thread(target=calculateSum, args=(n//2,))
startTime = time.time()
T1.start()
T2.start()
T1.join()
T2.join()
endTime = time.time()

print("Time taken in multi-thread = ", endTime - startTime)
```
```
Output:

Time taken in multi-thread = 5.456082820892334
```
These examples demonstrate that a single-threaded CPU-bound program can be faster than its multi-threaded counterpart due to GIL's restrictions. Consequently, GIL can introduce delays in multi-threaded CPU-bound Python programs.

### Why hasn't the GIL been Removed Yet?
Despite its limitations, the Global Interpreter Lock (GIL) remains in Python due to concerns about backward compatibility and the stability of [existing libraries](https://www.scaler.com/topics/python-libraries/), many of which are written in C/C++. Removing GIL risks breaking this foundational code. Attempts to replace it have led to issues like degraded performance in single-threaded and I/O-bound multi-threaded programs. The Python community prioritizes the reliability and efficiency of the language. Any alternative that significantly slows down existing applications is not favourable. Consequently, despite its drawbacks, GIL is retained to ensure the consistent performance and stability of Python programs.

### How to Deal with Python's GIL?
Addressing the challenges posed by Python's Global Interpreter Lock (GIL) can be approached in a couple of effective ways:

* **Using Multiprocessing**: A popular method to circumvent GIL limitations is through multiprocessing. By creating multiple processes instead of threads, each process operates with its own Python interpreter and memory space, thereby sidestepping the GIL. However, this approach should be used judiciously as processes are more resource-intensive than threads, and managing multiple processes can introduce significant overhead.

* **Choosing a Different Interpreter**: Python supports various interpreters, each with its own characteristics:

> **CPython**: The standard interpreter, written in C, includes GIL.

> **JPython**: A Java-based interpreter.

> **IronPython**: Developed in C#, primarily for .NET environments.

> **PyPy**: An alternative Python interpreter, implemented in Python, focusing on performance and efficiency.

> Except for CPython, other interpreters may not have a GIL, offering potential performance benefits. However, compatibility with existing libraries is a critical factor to consider when switching interpreters, as not all Python libraries may be available or function identically across different interpreters.

Conclusion
**GIL **in Python **is a mutex** that gives the control of the Python interpreter only to a single thread at a time.
It is necessary because of the existing libraries of Python which are written in C/C++.
Various ways are there to bypass GIL in Python like using multiple processes or using a different interpreter itself.






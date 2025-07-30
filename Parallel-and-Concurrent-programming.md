# Sequential vs. Parallel Computing

### Sequential computing

Sequential computing is the traditional programming approach where instructions are executed one after another by a single processor, with only one instruction being executed at a time; the processor's capabilities limit the speed of execution.

### Parallel computing

Parallel computing utilizes multiple processors working simultaneously on different parts of a task; this approach breaks down tasks into independent parts that can be executed in parallel.

#### Advantages of Parallel Computing

- Parallel computing significantly increases the overall throughput of a program by enabling faster completion of large or complex tasks that would be impractical for a single processor; it enables the computer to accomplish more tasks in a given amount of time.

- Parallel computing leveraging multiple processors makes it possible to solve problems too large or complex for a single processor; in many industries, the time saved using parallel computing often outweighs the costs of investing in specialized hardware.

#### Challenges of Parallel Computing

- Implementing parallel computing increases the complexity of programming, requiring careful coordination between processors to ensure efficient execution; adding more processors doesn't always result in a proportional increase in speed due to coordination overhead

- There may be waiting times between dependent tasks, which can affect overall performance

#### Real-World Applications

- Web search engines are one example of a real-world application that uses parallel computing to process millions of transactions every second
- Many other industries leverage parallel computing, where time savings translate directly to cost savings

### Key Takeaways

- Parallel computing offers significant performance benefits for tasks that can be effectively parallelized
- Implementing parallel solutions requires careful planning and coordination to overcome inherent challenges
- Parallel computing has grown in importance across various industries due to its ability to handle complex, data-intensive tasks; it is essential for solving large-scale computing problems in modern applications

---

# Four Classes of Computer Architecture (Flynn’s Taxonomy)

Parallel computing requires parallel hardware with multiple processors. Flynn's taxonomy classifies one of four multi-processor architectures based on its instruction streams and data streams:

## Single Instruction, Single Data (SISD)

- Sequential computer with a single processor unit
- Executes one series of instructions on one data element at a time

## Single Instruction, Multiple Data (SIMD)

- Parallel computer with multiple processing units
- All processors execute the same instruction simultaneously on different data elements
- Well-suited for applications performing repetitive operations on large datasets (for example, image processing)
- Modern GPUs often use SIMD instructions

## Multiple Instruction, Single Data (MISD)

- Each processing unit executes its own series of instructions on the same data stream
- Not a commonly used architecture due to limited practical applications

## Multiple Instruction, Multiple Data (MIMD)

- Each processing unit can execute different instructions on different datasets
- Most commonly used architecture found in multicore PCs, networked clusters, and supercomputers

### MIMD Subdivisions

#### Single Program, Multiple Data (SPMD)

- Multiple processing units execute copies of the same program simultaneously
- Processors can run asynchronously and execute different program parts based on conditional logic
- The most common style of parallel programming

#### Multiple Program, Multiple Data (MPMD)
- Processors execute different, independent programs simultaneously on different data
- Often uses a "host" or "manager" node to distribute work to other nodes and then collect results
- Less common than SPMD but useful for certain applications














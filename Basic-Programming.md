# Concurrency


Consider you are given a task of singing and eating at the same time. At a given instance of time either you would sing or you would eat as in both cases your mouth is involved. So in order to do this, you would eat for some time and then sing and repeat this until your food is finished or song is over. So you performed your tasks concurrently.

![image](https://user-images.githubusercontent.com/69865283/191718643-22f811a1-b08a-4cfa-93e5-182a12b26e9e.png)

Concurrency means executing multiple tasks at the same time but not necessarily simultaneously. In a concurrent application, two tasks can start, run, and complete in overlapping time periods i.e Task-2 can start even before Task-1 gets completed.

In the computer science world, the way how concurrency is achieved in various processors is different. In a single core environment (i.e your processor is having a single core), concurrency is achieved via a process called [context-switching](http://www.linfo.org/context_switch.html). If its a multi-core environment, concurrency can be achieved through parallelism.

![image](https://user-images.githubusercontent.com/69865283/191718704-5dd27ab6-b9c5-4374-bd01-313ff1ee43ef.png)

Execution of tasks in a single core environment. Tasks are context switched between one another.


# Parallelism

Consider you are given two tasks of cooking and speaking to your friend over the phone. You could do these two things simultaneously. You could cook as well as speak over the phone. Now you are doing your tasks parallelly.

Parallelism means performing two or more tasks simultaneously. Parallel computing in computer science refers to the process of performing multiple calculations simultaneously.

![image](https://user-images.githubusercontent.com/69865283/191719015-0b454d93-035e-4f82-8a27-6c63c01227af.png)

How is concurrency related to parallelism?
* Concurrency and Parallelism refer to computer architectures which focus on how our tasks or computations are performed.

* In a single core environment, concurrency happens with tasks executing over same time period via context switching i.e at a particular time period, only a single task gets executed.

* In a multi-core environment, concurrency can be achieved via parallelism in which multiple tasks are executed simultaneously.


# Threads

Threads are a sequence of execution of code which can be executed independently of one another. It is the smallest unit of tasks that can be executed by an OS. A program can be single threaded or multi-threaded.

# Process

A process is an instance of a running program. A program can have multiple processes. A process usually starts with a single thread i.e a primary thread but later down the line of execution it can create multiple threads.

![image](https://user-images.githubusercontent.com/69865283/191719275-b2c37df2-6b6b-415c-9f4c-4cb79f411df7.png)


# Synchronous
Imagine you were given to write two letters one to your mom and another to your best friend. You can not at the same time write two letters unless you are a pro ambidextrous.

In a synchronous programming model, tasks are executed one after another. Each task waits for any previous task to complete and then gets executed.


# Asynchronous

Imagine you were given to make a sandwich and wash your clothes in a washing machine. You could put your clothes in the washing machine and without waiting for it to be done, you could go and make the sandwich. Here you performed these two tasks asynchronously.

In an asynchronous programming model, when one task gets executed, you could switch to a different task without waiting for the previous to get completed.


![image](https://user-images.githubusercontent.com/69865283/191719441-d9ff5ec7-51d6-4014-8b94-680bea1c2822.png)

![image](https://user-images.githubusercontent.com/69865283/191719494-4be3af4a-34d8-4491-a029-7f66363383b0.png)

![image](https://user-images.githubusercontent.com/69865283/191719568-d698ef16-8579-4ea1-9ff7-2b09f63016d9.png)


![image](https://user-images.githubusercontent.com/69865283/191719605-ab17b27d-eb79-4f12-a016-f9f280da966e.png)


# Call by value

While calling the function, the entire value of the argument is copied to the function. The original (caller value) is not modified

# Call by reference

While calling the function, the pointer to the original value is get passed so no copy process is required. This can modify the original value. No need to copy the values.

# Method Signature

Only method name, parameters, return types are defined

Implementation is not defined.

---

# Serialization and deserialization

Serialization and deserialization in programming refer to the processes of converting data between in-memory representations (like objects or data structures) and a format suitable for storage or transmission. These processes are essential for saving, transferring, or re-using data across different systems or applications.

## **Serialization**
Serialization is the process of converting an in-memory object or data structure into a format that can be easily stored (e.g., in a file or database) or transmitted over a network.

**Common Serialization Formats**
- **JSON (JavaScript Object Notation):** Lightweight, human-readable, and widely used.
- **XML (eXtensible Markup Language):** Used for hierarchical data and legacy systems.
- **Binary Formats:**
  - **Protocol Buffers (Protobuf):** Compact and efficient.
  - **MessagePack:** Similar to JSON but more efficient.
- **Custom Formats:** Proprietary formats tailored for specific applications.

**Use Cases**
- Saving objects to a file.
- Transmitting data over a network (e.g., in APIs or messaging systems).
- Caching complex objects in memory.

**Example in Python:**
```python
import json

# Python dictionary (in-memory object)
data = {"name": "Alice", "age": 30}

# Serialize to JSON string
json_data = json.dumps(data)
print(json_data)  # Output: '{"name": "Alice", "age": 30}'
```

---

## **Deserialization**
Deserialization is the reverse process of converting serialized data back into an in-memory object or data structure.

**Use Cases**
- Reading stored objects from a file.
- Receiving and decoding data sent over a network.
- Converting cached data back into usable objects.

**Example in Python:**
```python
# JSON string
json_data = '{"name": "Alice", "age": 30}'

# Deserialize to Python dictionary
data = json.loads(json_data)
print(data)  # Output: {'name': 'Alice', 'age': 30}
```
---

**Serialization in Distributed Systems**
Serialization plays a crucial role in distributed systems for transmitting data between applications or services. Examples include:
1. **APIs:** Converting objects to JSON or XML for communication.
2. **Message Queues:** Sending serialized messages in RabbitMQ, Kafka, etc.
3. **Remote Procedure Calls (RPCs):** Frameworks like gRPC use Protobuf serialization for performance.

---

**Considerations for Serialization**
1. **Format Choice:** JSON and XML are human-readable, but Protobuf or MessagePack are more efficient for large data sets.
2. **Compatibility:** Schema evolution and backward compatibility are critical for binary formats like Protobuf.
3. **Security:** Deserialization of untrusted data can lead to vulnerabilities (e.g., deserialization attacks). Use libraries that validate data formats.

By mastering serialization and deserialization, programmers can ensure smooth data handling between applications, systems, or environments.



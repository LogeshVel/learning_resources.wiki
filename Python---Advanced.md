# **Strongly Typed vs. Weakly Typed**
This distinction focuses on **how strictly a language enforces type rules** during execution.

#### **Strongly Typed Languages**
- Variables have a type, and you cannot perform operations that are not allowed for that type without explicit conversion.
- Errors occur when you try to mix incompatible types.
- Example: Python, Java, Ruby

```python
x = "10"
y = 5
z = x + y  # TypeError: can't add str and int in Python
```

- To make it work, you need explicit conversion:
  ```python
  z = int(x) + y  # Correct
  ```

#### **Weakly Typed Languages**
- The language implicitly converts types when needed, even if it may lead to unexpected results.
- Example: JavaScript, PHP

```javascript
x = "10";
y = 5;
z = x + y;  // Output: "105" because JavaScript concatenates strings and numbers
```

---

# **Static Typing vs. Dynamic Typing**
This distinction focuses on **when type checking happens** (compile time or runtime).

#### **Statically Typed Languages**
- Types of variables are determined **at compile time**.
- You must declare variable types explicitly, or they are inferred by the compiler.
- Example: C, C++, Java, Go, Rust

```java
int x = 10;    // Variable type explicitly declared
x = "hello";   // Compile-time error: incompatible type
```

#### **Dynamically Typed Languages**
- Types of variables are determined **at runtime**.
- You don't declare types explicitly; the language figures them out.
- Example: Python, JavaScript, Ruby

```python
x = 10    # x is an integer
x = "hello"  # Now x is a string; no error
```

---

## How They Relate
- **Strong vs. Weak Typing**: Determines how strict type enforcement is during operations.
- **Static vs. Dynamic Typing**: Determines when the type information is applied and checked.

---

### Examples of Combinations
1. **Strongly Typed + Statically Typed**: Rust, Java
   - Errors occur at compile time, and types are strictly enforced.
   
2. **Strongly Typed + Dynamically Typed**: Python, Ruby
   - Types are checked at runtime, but type rules are enforced strictly.

3. **Weakly Typed + Dynamically Typed**: JavaScript, PHP
   - Types are flexible, and implicit conversions happen at runtime.

4. **Weakly Typed + Statically Typed**: C (arguably)
   - Types are declared and checked at compile time, but you can bypass them using casts.

---

# hash

[Hash](https://docs.python.org/3.5/reference/datamodel.html#object.__hash__)

--------

[Awsome Pythontips](https://book.pythontips.com/en/latest/)

***

# Dynamic Attributes

![image](https://user-images.githubusercontent.com/69865283/197094617-5ea23871-1d7f-44e3-bb06-cd247e2331fb.png)

![image](https://user-images.githubusercontent.com/69865283/197094818-86b2c017-4718-420a-be08-dd8b6ebbc435.png)


***

Still we could change the value by self._x = "somevalue". But it is not intended to do that. Since _var in python means its private, eventhough we can change we should not do that.. thats the reason for that _var.

![image](https://user-images.githubusercontent.com/69865283/197094922-634e8693-f664-4b69-a950-89ba43d95a2c.png)

# Advanced flow control

## while else

![image](https://user-images.githubusercontent.com/69865283/197397503-e7d72ffc-cde8-4833-bd28-131e496c167d.png)

![image](https://user-images.githubusercontent.com/69865283/197397872-f38c8d66-b2e7-4de3-85c8-e36f067101f8.png)

![image](https://user-images.githubusercontent.com/69865283/197398129-e000bf5c-7c10-4263-b1f8-578a9399b9a6.png)


## for else

The else clause executes after the loop completes normally. This means that the loop did not encounter a break statement. 

> Same as while else. but in the while else when the condition is false the else is executed and when the loop is terminated by break the else won't execute.

**In simple words, under normal condition else clause is executed.**

## try else

![image](https://user-images.githubusercontent.com/69865283/197399403-b115f418-bd41-46b0-ab77-240190552cd5.png)

![image](https://user-images.githubusercontent.com/69865283/197399472-332e3bbd-8b5c-464e-a385-2841c5211f5f.png)

![image](https://user-images.githubusercontent.com/69865283/197399517-03b573e9-b215-412d-9fcd-a5853de38e4e.png)

# Single dispatch

When the implementation is chosen based on the type of a single argument, this is known as single dispatch.

[Single dispatch](https://peps.python.org/pep-0443/#user-api)

![image](https://user-images.githubusercontent.com/69865283/197401455-fc328cbd-8ad5-4f09-9423-fcdc3fa1cd87.png)

![image](https://user-images.githubusercontent.com/69865283/197401473-688c9862-1ac2-40fe-bde7-455ac74070e4.png)

![image](https://user-images.githubusercontent.com/69865283/197401491-0629ea15-be11-4901-a58d-efb053ce5229.png)

# bytes

## bytes to str, hex

![image](https://user-images.githubusercontent.com/69865283/197660428-41899784-f56c-4cf5-999d-4a550e6f8400.png)

![image](https://user-images.githubusercontent.com/69865283/197660661-75d116ce-4b36-4e83-962d-31892dedd4fe.png)

## bytearray

![image](https://user-images.githubusercontent.com/69865283/197660732-99232c92-8a9a-4ff7-b6bd-62f34ac8041d.png)

![image](https://user-images.githubusercontent.com/69865283/197660864-f20c5f2f-6d75-4475-a977-c9669b438e03.png)

![image](https://user-images.githubusercontent.com/69865283/197661006-702c8d75-ca02-4d77-84fe-5d640ebccefa.png)


# Descriptors

## Property decorator

![image](https://user-images.githubusercontent.com/69865283/197662655-897f3d82-3913-4bdc-85b0-91fefe59206a.png)

![image](https://user-images.githubusercontent.com/69865283/197663460-b951720a-0f36-4595-b974-3518917772ab.png)

![image](https://user-images.githubusercontent.com/69865283/197663588-0cb644c7-db3d-4d2d-8b93-7e862b6aad7e.png)

## Descriptors

Any object which defines the methods ```__get__(), __set__(), or __delete__()```.

>  Property is a descriptor

> property uses the decorator for the same result. But if we have 3 methods(get, set and del) and then give it to the proprty(fget, fset, fel, doc) then its the Descriptors.

> descriptors are a low-level mechanism that lets you hook into an object's attributes being accessed. Properties are a high-level application of this; that is, properties are implemented using descriptors. Or, better yet, properties are descriptors that are already provided for you in the standard library.

![image](https://user-images.githubusercontent.com/69865283/197664337-c3657763-93e7-4a5b-9b53-d5c3cb2f5929.png)


![image](https://user-images.githubusercontent.com/69865283/197664450-7e7ff883-9bd3-48c2-9e8f-a9118abe37a9.png)

[descriptor-howto-guide](https://docs.python.org/3/howto/descriptor.html#descriptor-howto-guide)

[Implementing Descriptors](https://docs.python.org/3/reference/datamodel.html#descriptors)


![image](https://user-images.githubusercontent.com/69865283/197665544-0a362f34-28df-40de-9be9-2bd22de6eeeb.png)

*Note: Descriptors. We can bind getter, setter (and deleter) functions **into a separate class**, which denotes the property class 

Descriptors - property( fget, fset, fdel, doc)

propperty = @property, @attr.setter,...


![image](https://user-images.githubusercontent.com/69865283/197663879-6f8d3392-3700-4d77-9b0d-c4a139058c18.png)

## implementing descriptor

![image](https://user-images.githubusercontent.com/69865283/197666565-a98f59c5-68b3-4e0e-bfe9-b8fe36167588.png)

## ex

![image](https://user-images.githubusercontent.com/69865283/197667460-b8a72a26-20b5-4ece-8cd3-276708f865cf.png)


in the above example we could see that the in the init the values are assigned for the property and in the body of the class the descriptors is created for that property. Positive() class has the get, set and del methods. So here, **binding getter, setter (and deleter) functions into a separate class**

Also, the body of the class is first executed and then the init will be executed. So binding happens and then init will happen.

ex:

![image](https://user-images.githubusercontent.com/69865283/197667789-7b5af8d4-b7d1-4e3f-bb67-b31d54016c1d.png)


## backend of descriptor

![image](https://user-images.githubusercontent.com/69865283/197667976-b93fb375-a384-4f12-b556-6bd839fa0509.png)

![image](https://user-images.githubusercontent.com/69865283/197668207-258ab151-f095-414a-86bc-fb05867f0ffe.png)

# Data vs Non-Data descriptors

![image](https://user-images.githubusercontent.com/69865283/197668871-ca7f2a6e-0516-4a6f-93b9-1301697b1f79.png)

## Attributes Lookup precedence

![image](https://user-images.githubusercontent.com/69865283/197669096-539e4a99-d95e-40a8-b269-00804d684758.png)

![image](https://user-images.githubusercontent.com/69865283/197669145-eb4288ed-1e5a-4f4d-9a3e-0993df3d189c.png)

# \_\_new\_\_

```__new__``` is a static method that returns the object for the class. 

![image](https://user-images.githubusercontent.com/69865283/197914567-05dc1f8d-1091-4354-85c2-98ce029bf4eb.png)

**The Object created by the new method is been used by the init to initialize the values for the create instance.**

## \_\_new\_\_ vs \_\_init\_\_ 

new - creation 

init - initialization

![image](https://user-images.githubusercontent.com/69865283/197914046-70089400-b8c0-4be7-9b90-4b62f1d5b5c8.png)

![image](https://user-images.githubusercontent.com/69865283/197914222-ff4834aa-cf89-4544-895f-f075e50d996a.png)

# Metaclass

> not much info i have provided

![image](https://user-images.githubusercontent.com/69865283/197915213-c878567b-3d8e-4ea8-9d5a-cb918c1aba48.png)

![image](https://user-images.githubusercontent.com/69865283/197915298-c68c8816-6f20-4b08-99a4-cf301600bcfd.png)


![image](https://user-images.githubusercontent.com/69865283/197915467-15aacc0a-3ff3-4385-9e3d-0165e8d1d2cc.png)

# Abstract Class

![image](https://user-images.githubusercontent.com/69865283/197917555-d2ebebdd-b872-4d62-b3bc-885170f8a63c.png)


![image](https://user-images.githubusercontent.com/69865283/197917658-288c1f1d-9830-40c6-992a-512b9963cf97.png)

![image](https://user-images.githubusercontent.com/69865283/197917785-47c6a231-ded7-4f67-a1cf-ec51d16b6552.png)


![image](https://user-images.githubusercontent.com/69865283/197917850-a3bd0625-65af-4795-9c45-37d8585afc86.png)

![image](https://user-images.githubusercontent.com/69865283/197917874-991a1be9-8883-4360-af3f-e2f66cf337a2.png)

![image](https://user-images.githubusercontent.com/69865283/197917914-81007fc6-b800-4b8d-acdd-2a3b52768fc7.png)

![image](https://user-images.githubusercontent.com/69865283/197917949-020b580d-1e3a-4c24-b49b-185d1bcee120.png)

![image](https://user-images.githubusercontent.com/69865283/197918109-2a629f6d-3fe7-4286-b614-8fedec4097e7.png)

![image](https://user-images.githubusercontent.com/69865283/197918131-e88a3f38-9a30-4016-a2da-9acc519a34e3.png)


![image](https://user-images.githubusercontent.com/69865283/197918234-1758a6d9-45ca-472e-afb2-d70ebf7887fb.png)


## ABC library helps to create the Abstract class 

![image](https://user-images.githubusercontent.com/69865283/197918462-6fe8217f-ffe0-4e3e-b917-c7b58096ecd7.png)

## abstract method

![image](https://user-images.githubusercontent.com/69865283/197920594-0df78757-d436-4cea-92a0-bdb18d0aa3c7.png)

![image](https://user-images.githubusercontent.com/69865283/197920619-6ae25a95-cbea-4018-9f91-b772779dc410.png)

# Concrete class

Opposite to the abstract class.. We can create object for the concrete class.







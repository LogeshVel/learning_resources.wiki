
# How Python runs the source code

When people talk about “compiled languages”, they often think about
languages like C. In C, the process of running a program looks something
like this (simplified):

you write the source code;

you use a compiler which turns your source code into
machine language that the CPU of your computer understands;

every different family of CPUs uses a different machine language,
so computer architectures (e.g. Windows versus Mac) needs a
different compiler;

but once you have the compiled machine language, you no longer need
either the source code or the compiler;

on the other hand, the compiled code will only run on one family
of machines, so you need a separate Windows and Mac version of
your program.

When people talk about “interpreted languages”, they usually are
thinking of something like this:

you write the source code;

you use an interpreter which looks at the source code and
directly executes the statements, without compiling it to
machine language first;

so to run code in an interpreted language, you must have both
the source code and the interpreter;

and a single program (the source code) will run on any machine
with the right interpreter.

Python, like most languages for, oh, about forty years, combines
elements of both:

you write the source code;

when you use the interpreter, it first compiles the source
code into “byte code”;

unlike machine code, which is specific to a family of CPUs and
machine architectures, the byte code is independent of what sort
of machine you are using;

the interpreter then has a “virtual machine” which knows how to
run the byte code; think of it as a simulated CPU;

like compiled languages, there is an intermediate form (the byte
code) between what you write (source code) and what gets run by
the actual CPU;

so you can compile Python code into a .pyc file and then run that
compiled version instead of the source code;

but like interpreted languages, the byte code doesn’t run directly
on the CPU of your computer; you still need the interpreter to
run the byte code;

which means that the same .py or .pyc file can be used on any
machine that has the right interpreter;

some Python interpreters, like PyPy, include a “Just In Time”
compiler which turn parts of the byte-code into machine language
as needed, for extra speed, without losing the advantages of
having an interpreter.

These days, most modern languages have elements of both. Interpreters
nearly always have an intermediate compiled form that runs in a virtual
machine; compilers sometimes have a built-in interpreter.

[Refer link](https://discuss.python.org/t/is-python-a-compiled-language-or-an-interpreted-language/6556/3)

---

# CWD in Python

Current working directory in a file will not give the directory path of the file in which we use cwd. It will return the dir path where the execution happens. Use OS module for that

![image](https://github.com/user-attachments/assets/3a13e6a8-a58c-466c-aa07-a033fd54dc5c)


--------

# Parameter kind

[Official link](https://docs.python.org/3/library/inspect.html#inspect.Parameter.kind)

![image](https://github.com/user-attachments/assets/eaf7defa-5958-4e6a-b659-e0cc4e355826)

![image](https://github.com/user-attachments/assets/d953964b-973b-4899-9cf8-848c888f0840)

![image](https://github.com/user-attachments/assets/e5742e96-2de5-44be-a6b2-7a757f0864ac)

![image](https://github.com/user-attachments/assets/4dbb9358-70e7-4168-917f-cc9ef60a8a31)

![image](https://github.com/user-attachments/assets/3f5b62be-36cb-41d5-80b7-a32f5cc95766)


[Refer link](https://realpython.com/python-asterisk-and-slash-special-parameters/#:~:text=your%20Python%20functions.-,In%20Short%3A%20The%20Python%20Asterisk%20and%20Slash%20Control%20How%20to,keyword%20arguments%20to%20your%20functions.&text=You%20can%20also%20use%20both%20symbols%20together.)

[PEP 3102 – Keyword-Only Arguments](https://peps.python.org/pep-3102/) defines the use of the asterisk in terms of an argument, while [PEP 570 – Python Positional-Only Parameters](https://peps.python.org/pep-0570/) defines the slash in terms of a parameter, although symbol also shows up briefly. PEP 570 also uses the words parameter and argument interchangeably.

**Positional argument, Default argument, Variable length arguments, Named arguments, Variable length keyword arguments**

If you want to call a function by passing one argument only with the name of the argument then u ca use the named argument.

```python
def printf(val):
    print(val)

printf("Positional")
printf(val="Keyword argument")
```
What if you want to call the ```printf``` function with the keyword name, for this u can use named argument style.

```python
def printf(*, val):
    print(val)
```
If you try to call this function like this ```printf("Positional")``` then you will get an error like this ```TypeError: printf() takes 0 positional arguments but 1 was given```

Becoz we made this function to accept only keyword argument.

only this ```printf(val="Keyword argument")``` and this will work

```python
def printf(*, val):
    print(val)

d = {"val": "Keyword argument"}
printf(**d)
```

**Orders**
```python
def get_student(name, grade='Five', *args, age, **kwargs):
    print(name, age, grade)
```

---------
[Single underscore and double underscore](https://stackoverflow.com/questions/1301346/what-is-the-meaning-of-single-and-double-underscore-before-an-object-name)
---------

# Dict keys - why not list

Because lists are mutable, dict keys need to be hashable, and hashing mutable objects is a bad idea because hash values should be computed on the basis of instance attributes.

[Python doc](https://wiki.python.org/moin/DictionaryKeys)





----------
![image](https://github.com/LogeshVel/learning_resources/assets/69865283/f5112008-b00e-4211-b04e-45c8b78ef659)


![image](https://github.com/LogeshVel/learning_resources/assets/69865283/bef4c529-70d6-42f5-bc1c-6f7544cfe099)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/b098b560-01ff-461f-8c57-55140b1e7dbe)

# list.sort() sorted(iterable)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/80253f30-5355-4da5-8ee5-83d1d3bbacc1)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/f74cf407-f864-4d96-a5d9-dea425ecfaff)


![image](https://github.com/LogeshVel/learning_resources/assets/69865283/9badb062-2490-458f-bd9d-a2d78bd47de0)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/d9fca801-1f74-4006-9d53-f71367953f48)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/f2d23a2d-7090-4089-a195-6c8570abe17a)

# fabs

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/d0d8c180-ec43-4c69-916b-601d1961aa90)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/8aa5cc30-b35c-4db8-80db-181c9bb81610)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/90366101-64b0-4340-bb9b-1cf49f8312ca)


abs (built in) - positive number
fabs (provided by math module) - positive floating point number

# format specifier

[formatted-string-literals](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)

[format-examples](https://docs.python.org/3/library/string.html#format-examples)

![image](https://user-images.githubusercontent.com/69865283/197389989-67baa12d-aa67-4c62-82df-a23b135af643.png)

![image](https://user-images.githubusercontent.com/69865283/197390686-3eac5a4b-eb09-4981-ab6b-9004513554c0.png)


![image](https://user-images.githubusercontent.com/69865283/197390246-6ce088c2-d1ee-41d7-9f2f-2cb1049a7521.png)

![image](https://user-images.githubusercontent.com/69865283/197390451-1a1cdd24-d0c7-4191-aeaf-444b420b68ea.png)

![image](https://user-images.githubusercontent.com/69865283/197390521-7b68406c-97bf-4a8e-9e3d-17bfb37c2417.png)

## template string

![image](https://user-images.githubusercontent.com/69865283/197390583-9965ef26-bf13-41ad-9e1b-f8a0d085f8a8.png)




# Boolean type conversion

## int(Boolean)
![image](https://user-images.githubusercontent.com/69865283/197210603-6b51e622-5782-4919-9d5f-9545bf10cff1.png)

## float(Boolean)

![image](https://user-images.githubusercontent.com/69865283/197210793-59a96f8a-0d5b-4d6c-b608-9c25ad47db6b.png)

## list(Boolean)
![image](https://user-images.githubusercontent.com/69865283/197211220-13390936-90b6-411e-8d69-d4a387fd2952.png)

# int attributes

## dir()

![image](https://user-images.githubusercontent.com/69865283/197388911-b0f9066d-6487-4d82-9690-ca51ed6cd796.png)

![image](https://user-images.githubusercontent.com/69865283/197389107-94cd9b02-92df-442a-9693-d06bc21deafe.png)


![image](https://user-images.githubusercontent.com/69865283/197388889-5bb94982-3080-43d6-9416-eebfa76e8963.png)


![image](https://user-images.githubusercontent.com/69865283/197660085-4f59bd88-d760-4d0e-9875-7616dba9e012.png)



# globals()

The globals() method returns a dictionary with all the global variables and symbols for the current program.

The globals() method doesn't take any parameters.

![image](https://user-images.githubusercontent.com/69865283/197389381-f6aa0f83-f966-49bb-b7f8-c8d77bd23b6c.png)

# locals()

The locals() method returns a dictionary with all the local variables and symbols for the current program.

The locals() method doesn't take any parameters.

![image](https://user-images.githubusercontent.com/69865283/197389482-d62a21eb-ea77-4129-9965-00b4fdd73ab9.png)


# help()

help gives the information about the python thing.

![image](https://user-images.githubusercontent.com/69865283/197324666-c9c2ec5e-495d-4995-8cfe-842edb9a775a.png)

## \_\_name\_\_ and \_\_doc\_\_

![image](https://user-images.githubusercontent.com/69865283/197324774-81f549e9-175b-4f16-91a3-51284505fca6.png)

# count words in doc

![image](https://user-images.githubusercontent.com/69865283/197370630-2f2a2257-48cc-44ef-8981-ad1288d30091.png)

# iter()

![image](https://user-images.githubusercontent.com/69865283/197371429-cec3cf10-fa54-432b-8628-577f1f80c744.png)


## extended iter()

![image](https://user-images.githubusercontent.com/69865283/197370844-cee6abf7-32b7-43ff-bbc2-3345ee6324de.png)

![image](https://user-images.githubusercontent.com/69865283/197370856-af2b0889-ffb7-42aa-93fe-5a03e619a789.png)

![image](https://user-images.githubusercontent.com/69865283/197371257-84398098-90b7-4501-bfc6-0ebb182f8579.png)

**Extended iter and iter() are not the same. iter() takes iterable as the input whereas the extended iter(callable, end_match).**

# isinstance()

![image](https://user-images.githubusercontent.com/69865283/197375783-f3764011-28cb-44b1-b4ff-c84c8012b130.png)

![image](https://user-images.githubusercontent.com/69865283/197375799-1d01bf53-592b-455c-820f-48a772e5c1d5.png)

![image](https://user-images.githubusercontent.com/69865283/197375946-d0a6bd45-cf87-42b0-b4be-3de7b02a857d.png)

# issubclass()

```issubclass(ClassToChk, BaseClass))```

![image](https://user-images.githubusercontent.com/69865283/197376023-4114e5e3-6043-459f-9c67-e68b3d3c4629.png)

![image](https://user-images.githubusercontent.com/69865283/197376064-d7140ed1-b2ab-4983-8860-fe90a9086c29.png)



# Class

![image](https://user-images.githubusercontent.com/69865283/197093437-833a40e5-b65b-4080-bfe1-3842b4f6cf42.png)


![image](https://user-images.githubusercontent.com/69865283/197093387-369589ce-39d8-446a-bb4e-03aa77c2b2bc.png)

![image](https://user-images.githubusercontent.com/69865283/197093501-aa12531e-9b77-4170-ae79-9fbbd5ceecc8.png)

![image](https://user-images.githubusercontent.com/69865283/197093636-1c1de78e-a520-4c1c-8d18-10da1122f95a.png)

![image](https://user-images.githubusercontent.com/69865283/197093692-3ca4baf3-d5b7-44d9-91a1-d7ea075f392f.png)




# vars()

![image](https://user-images.githubusercontent.com/69865283/197206212-608bd9e2-e83f-432a-af28-02cce92c28f9.png)


![image](https://user-images.githubusercontent.com/69865283/197206404-de6ccecb-e517-4017-bfcb-6f6aba93d642.png)

## \_\_dict\_\_

![image](https://user-images.githubusercontent.com/69865283/197206507-a3d63b30-2f1f-4841-836d-8b3280cbcbaf.png)


# Modules and Packages

Packages and Modules are the way to organize the related code.

A module typically corresponds to a single source file, and you load modules into programs by using the import keyword. When you import a module, it is represented by an object of type module, and you can interact with it like any other object. 

A package in Python is just a special type of module.

Packages are generally represented by **directories **in the file system, while modules are represented by **single files**. 

Here fastapi is the Package. fastapi.middleware.cors is Module.

![image](https://user-images.githubusercontent.com/69865283/197315331-c318bd30-7ade-485f-9e73-25316647e7da.png)

![image](https://user-images.githubusercontent.com/69865283/197315845-9edcbd3a-111f-4b12-b6a5-76073c3b1340.png)


# sys.path

The Python looks for the imported module in the system path variable.

![image](https://user-images.githubusercontent.com/69865283/197315405-1f1435a5-fb1e-4034-89f1-d630772e71d4.png)

# PYTHONPATH

It is an environmental variable that has the system path from where the Python program will look for the modules.

[docs](https://docs.python.org/3.10/using/cmdline.html#envvar-PYTHONPATH)

# absolute imports

Importing a module by giving the full path.

![image](https://user-images.githubusercontent.com/69865283/197315884-f2a4688d-faa2-450a-9ee2-497013b2a883.png)

![image](https://user-images.githubusercontent.com/69865283/197316106-2fabc9c1-f4f8-453c-9412-3f233d3905dd.png)


# relative imports

Importing a module by giving the relative path from the current file.

![image](https://user-images.githubusercontent.com/69865283/197315952-dee8d0b1-c294-4b05-8b7c-95ad37cf9197.png)


![image](https://user-images.githubusercontent.com/69865283/197316059-517b05da-90b9-49c9-a69f-e12a023bb678.png)

![image](https://user-images.githubusercontent.com/69865283/197316132-aeded936-dbdb-453a-96fe-eca41a4cd032.png)


# Conditionals

![image](https://user-images.githubusercontent.com/69865283/197316897-cd6b0bda-67e2-41ef-9e36-7211d2d6536d.png)

[Conditional Expression](https://peps.python.org/pep-0308/)

# lambda

![image](https://user-images.githubusercontent.com/69865283/197317157-bf7ede21-1bb5-4b92-84af-1cef172421fa.png)

# callable

The callable() function returns True if the specified object is callable, otherwise it returns False.

![image](https://user-images.githubusercontent.com/69865283/197317239-cf22ae78-0881-457f-b5c5-e51b7291a47f.png)


# *args **kwargs

- *args and **kwargs are special Python keywords that are used to pass the variable length of arguments to a function

- When using them together, *args should come before **kwargs

- The words “args” and “kwargs” are only a convention, you can use any name of your choice

![image](https://user-images.githubusercontent.com/69865283/197318218-3b647655-4f25-4e83-b719-cce9bce745a8.png)

![image](https://user-images.githubusercontent.com/69865283/197318268-f7d8850e-d587-46b5-8c8c-d7e4f466b5ed.png)


![image](https://user-images.githubusercontent.com/69865283/197318691-5f56d829-15f5-4687-9a3e-8bb8a63f30ed.png)

![image](https://user-images.githubusercontent.com/69865283/197318753-17f0b2a1-8ae7-4c76-bd11-0c13cff6e900.png)

![image](https://user-images.githubusercontent.com/69865283/197318814-cda3b260-ca84-4b72-bb4e-6cd87496baa5.png)


arguments after the *args must be passed as the key word argument else it will raise an error.

![image](https://user-images.githubusercontent.com/69865283/197318886-d7b8334b-d9c3-4c4d-b12a-da563407344d.png)

Simply, in the function definition, the *args is the last parameter that is positional after this everything must be key word. **kwargs must be the last parameter in the function definition.

![image](https://user-images.githubusercontent.com/69865283/197318964-ee7888bc-ced4-4a67-baa8-f5247004bd22.png)

its all about packing and unpacking. * in the arguments is to say to unpack the iterable elements. if * is not specified at the time of calling the function with the iterables for the *args then it will take as the single positional arguments. Since we haven't specified to unpack the list or tuple that i sent as the individual positional arguments. Instead they are treated as the single positional argument.

\* unpacks the iterables(list and tuple in our example) and calls the function and each element will be passed as the individual arguments.

![image](https://user-images.githubusercontent.com/69865283/197319093-e2323ab6-0af0-4f5d-9423-d44a0b21141e.png)

The same goes for the **kwargs. we need to give ** while calling the function with the **kwargs paramater with the dict argument.

# zip

To loop through the two or more iterable at the same time.

If one iterable contains more items, these items are ignored.

![image](https://user-images.githubusercontent.com/69865283/197320044-968382e0-ab3e-441d-8e28-a409fca71ef7.png)

Zip does the transposition. Converting rows to colums colums to row

![image](https://user-images.githubusercontent.com/69865283/197320459-84e1e50f-a47e-4eb5-8a44-4f0ef1766bac.png)

# inner(local) function

The function defined inside another function is called inner function. That inner function is not an attribute of the outer function. The inner function is just an another function but that is defined inside a function.

![image](https://user-images.githubusercontent.com/69865283/197321727-83ac8541-d71a-43d8-9244-33f6694ae8af.png)

## first class function

In Python, all fucntions are first class function. Meaning they are treated  like any other object type.

![image](https://user-images.githubusercontent.com/69865283/197321798-f8db0f3e-586b-4ff9-91c6-a3a4b61d3b16.png)

# Closures

A Closure is a function object that remembers values in enclosing scopes even if they are not present in memory.

**enclosing scope - the scope that encloses that**

**enclosing function - outer function**


> Firstly, a Nested Function is a function defined inside another function. It's very important to note that the nested functions can access the variables of the enclosing scope. However, at least in python, they are only readonly. However, one can use the "nonlocal" keyword explicitly with these variables in order to modify them. [link](https://www.learnpython.org/en/Closures)


Closures maintains the reference to objects from earlier scopes.

Here the value of x is binded to the local fucntion but we haven't called that local function in its scope(inside the outer function). instead we have called that inner function from the global scope by making the outer fucntion to return the inner function. While doing so we need to remember the previous scope of that function to use the variable x while invoking that inner funtion outside of the outer function.

![image](https://user-images.githubusercontent.com/69865283/197321887-717d5847-681f-4983-9d7f-9d1d4853c0c3.png)

When the new binding happen it doesn't modifies the existing values of the different scopes

![image](https://user-images.githubusercontent.com/69865283/197322053-8426e1e8-bc2a-4816-bd55-289e46eed44e.png)


## global

to modify the global variable values inside a function instead of creating new variable we could use the global keyword.

![image](https://user-images.githubusercontent.com/69865283/197322108-9e287927-f69b-49af-b842-e4de24b11aaf.png)

## nonlocal

nonlocal keyword introduces the enclosing namespace variable to the local function (local namespace)

(introduces names from enclosing namespaces into the local namespace). You will get an error (SyntaxError) if the name doesn't exists

![image](https://user-images.githubusercontent.com/69865283/197322198-398ac37e-fbf3-4940-af78-a8abe9ee945d.png)


# decorators

modify or enhance functions without changing their definition

**The Decorator takes callable object and returns a callable object.**

The callable can be of - class, function..


![image](https://user-images.githubusercontent.com/69865283/197322968-010cddf0-6275-4d2d-9121-d092a54a1201.png)

![image](https://user-images.githubusercontent.com/69865283/197322976-4cd544ec-676c-4917-9495-99d5e6c4b169.png)

![image](https://user-images.githubusercontent.com/69865283/197322993-1584352c-0d7f-45bd-a204-bcef7f50ac75.png)

The last function object result is compiled. 

![image](https://user-images.githubusercontent.com/69865283/197323037-8f40f2dd-095d-42e6-8b70-5a7f16be1384.png)

## classes as decorators

![image](https://user-images.githubusercontent.com/69865283/197323598-e41fa60f-5969-4945-b6b1-6ec3023e38c3.png)

![image](https://user-images.githubusercontent.com/69865283/197323627-eff98e5a-87bd-4d68-a863-6f0895b629ff.png)

![image](https://user-images.githubusercontent.com/69865283/197323672-2f1e7722-4bf3-4596-9692-dc235ad132dd.png)


## instances as decorators

![image](https://user-images.githubusercontent.com/69865283/197323703-55b0708f-c44b-4056-a9a2-6318675ef231.png)

![image](https://user-images.githubusercontent.com/69865283/197323717-0d739d9b-3707-40c5-9bec-f3d416a7b831.png)


![image](https://user-images.githubusercontent.com/69865283/197323784-9e8afd1e-7720-4c1d-873d-eabf9dc26b3a.png)

## multiple decorators

![image](https://user-images.githubusercontent.com/69865283/197323837-4473f333-cc3f-4532-999e-bd5e889f7c6a.png)

First, nearby decorator is called and got the callable return and repeat the steps.

![image](https://user-images.githubusercontent.com/69865283/197323846-66afa054-ba7e-4b22-92aa-a6be3fae2272.png)

then, 

![image](https://user-images.githubusercontent.com/69865283/197323880-a1612bd1-0509-4dba-ab78-7879d8793c6a.png)

finally,

![image](https://user-images.githubusercontent.com/69865283/197323891-17503f94-5883-46cb-b468-2293db6a23eb.png)



# Attributes

## class attributes

class attributes are class variables that are inherited by every object of a class. 

The value of class attributes remain the same for every new object.

class attributes are defined outside the ```__init__()``` function.


## instance attributes

Instance attributes, which are defined in the ```__init__()``` function, are instance variables that allow us to define different values for each object of a class.

![image](https://user-images.githubusercontent.com/69865283/197326481-69cec03f-a9f9-4cbb-8d31-83cf0eb3d092.png)

![image](https://user-images.githubusercontent.com/69865283/197326484-10512311-b065-4c34-9092-78126d703dbd.png)

![image](https://user-images.githubusercontent.com/69865283/197326531-0e8b4e91-dfed-4dfd-aa1e-fab96299a292.png)


# class method

**A class method is a method that is bound to the class and not the object of the class.**

They have the access to the state of the class as it takes a class parameter that points to the class and not the object instance.

It can modify a class state that would apply across all the instances of the class. 

For example, it can modify a class variable that will be applicable to all the instances.

A class method receives the class as an implicit first argument, just like an instance method receives the instance.

A class method can be called either on the class (such as ```C.f()```) or on an instance (such as ```C().f()```).


> Class method is intended to access, modify and work with the class attributes.

![image](https://user-images.githubusercontent.com/69865283/197329897-7d04b2ff-7c08-4ac2-9ded-afa72ab6d115.png)

Class methods also used as the factory methods.

> Factory method is a creational design pattern which solves the problem of creating product objects without specifying their concrete classes. The Factory Method defines a method, which should be used for creating objects instead of using a direct constructor call ( new operator).

## named constructor

 Able to create instances. 

> have a class method that returns the object of the class. (which means we use this class method to create an object that is the contructor.) 

![image](https://user-images.githubusercontent.com/69865283/197330288-e9a06b5b-cc49-4767-ba28-d1bde5e67ed6.png)


# static method (kindoff utility method)

[Py Doc](https://docs.python.org/3/library/functions.html#staticmethod)

**Static methods** in Python are extremely similar to **Python class level methods**, the difference being that a static method is also (like class method) bound to a class rather than the objects for that class. 

This means that a **static method can be called without an object for that class**. 

This also means that static methods cannot modify the state of an object as they are not bound to it.

_**We generally use static methods to create utility functions**_. like finding cubes, like that stuffs...only utilities

Static methods have a very clear use-case. When we need some functionality not with respect to an Object but with respect to the complete class, we make a method static. This is pretty much advantageous when we need to create Utility methods as they aren’t tied to an object lifecycle usually. Finally, note that in a static method, we don’t need the self to be passed as the first argument. 

A static method can be called either on the class (such as ```C.f()```) or on an instance (such as ```C().f()```).

> Simply, the Static method is a normal function inside the class. It has no self or cls parameter to be passed.


![image](https://user-images.githubusercontent.com/69865283/197328707-447d4fc4-7c8c-4496-8698-d7a7ef2bb7bb.png)

Trying to access the instance variable inside the static method

![image](https://user-images.githubusercontent.com/69865283/197328816-ef389087-002c-4572-aaf8-6c10c3beab08.png)

trying to access and modify the class variables

![image](https://user-images.githubusercontent.com/69865283/197329663-b2722d14-64ca-4663-b6ef-dee8816703d5.png)


## inheritance and overriding static method

![image](https://user-images.githubusercontent.com/69865283/197330959-3558211d-ebf7-4c66-b77a-b65c6bc67c53.png)

Now, due to the explicit mention of which static method to use we lose our inheritance ability.

TO solve this,

![image](https://user-images.githubusercontent.com/69865283/197331007-1a03ce2c-2859-4854-bcb6-fcd5ae98be22.png)

here overriding of the static method works. 

> If it is explicit its done. we can't do anything.

## static vs class vs instance methods

- static method is the utility method inside the class and it doesnot modify the state of the class or instance.

- class method deals with the class variables. and controls the state of the class across all the instances

- instance method deals with the instance variables and stuffs. It doesnot intend to change the class state. only controls the instance state.

![image](https://user-images.githubusercontent.com/69865283/197330020-a7896571-3130-48f3-bf7f-6d57f254236c.png)

# @property

To make the method as an attribute to access the value of the variable.

We can use the @property decorator on any method of a class and use the method as a property.

The @property decorator also makes the usage of getters and setters much easier/

- Lets say we have to make the some attribute to be protected and not modified directly, and only get and set by the getters and setters.

![image](https://user-images.githubusercontent.com/69865283/197340159-52c70503-fdba-4f88-89f2-9ee251e9eb38.png)


![image](https://user-images.githubusercontent.com/69865283/197340392-4b9ea025-ceb4-4521-bead-488648578b4a.png)

The property name should be always same (we can name anything but it should be same) in the highlighted places.

![image](https://user-images.githubusercontent.com/69865283/197340692-ea5f27e4-cc4b-4a86-942a-a8f8273ee85d.png)

![image](https://user-images.githubusercontent.com/69865283/197340983-2f486758-bd35-4828-9690-1787ced46cbd.png)

Specifically, you can define three methods for a property:

- A getter - to access the value of the attribute.
- A setter - to set the value of the attribute.
- A deleter - to delete the instance attribute.

![image](https://user-images.githubusercontent.com/69865283/197341437-8cc137c2-8770-4606-82db-c4c085d4a220.png)

You don't necessarily have to define all three methods for every property. You can define read-only properties by only including a getter method. You could also choose to define a getter and setter without a deleter.

> We could do this job without the @property decorator but using the @property is more Pythonic way of doing it. 


## Providing Write-Only Attributes

![image](https://user-images.githubusercontent.com/69865283/197341738-bb1a96fa-ddea-4974-aeee-3da20e56e990.png)

![image](https://user-images.githubusercontent.com/69865283/197341754-e6580da4-357d-46e2-8142-c253b744f0a4.png)

Properties are the [Pythonic](https://realpython.com/learning-paths/writing-pythonic-code/) way to create managed attributes in your classes.

**By using the @property decorator we could create new attribute to the class. But by convention it should give some meaning(should manage the attributes)**

Useful property method

![image](https://user-images.githubusercontent.com/69865283/197342166-ffcd33d0-c40d-410d-ae23-df1f2599a6bd.png)

## property in inheritance

![image](https://user-images.githubusercontent.com/69865283/197342822-469049f5-5962-42b0-b0b1-fba1b664d346.png)


this raises the error in line 12. name 'person_age' is not defined

*The Property name is not inherited we need to explicitly specify that.

![image](https://user-images.githubusercontent.com/69865283/197342947-844030ca-114d-40e0-b737-38312453339d.png)

# properties and class methods

![image](https://user-images.githubusercontent.com/69865283/197343523-74f13958-2d56-4984-a287-90488d627dd0.png)

# String representation of Python objects

str() and repr() functions for making string representations from Python objects which call the methods ```__str__() __repr__()```

![image](https://user-images.githubusercontent.com/69865283/197209543-b2e1a8e1-49f1-4793-91a9-245bd4dd2c19.png)

why do we need 2 methods?

![image](https://user-images.githubusercontent.com/69865283/197344502-84571b0e-c607-4cff-8e49-d7eb1f3faea7.png)


## repr()

![image](https://user-images.githubusercontent.com/69865283/197344204-09554a11-b629-4ccf-a9e2-284c865fa86f.png)

![image](https://user-images.githubusercontent.com/69865283/197344220-4503d757-0f20-4479-bcc3-870fa31473ab.png)

![image](https://user-images.githubusercontent.com/69865283/197344252-cea3fd8e-6330-425a-916d-8b8803de0b17.png)

![image](https://user-images.githubusercontent.com/69865283/197344374-f5cb0774-85c6-42d7-a7dc-d6c1753a8ed5.png)


## str()

![image](https://user-images.githubusercontent.com/69865283/197344453-55cb3b05-246a-4bde-9357-44f16da3a754.png)


![image](https://user-images.githubusercontent.com/69865283/197344277-8da03574-7df9-4286-b674-537abab4074f.png)

![image](https://user-images.githubusercontent.com/69865283/197344580-c14b5057-2e3e-4a2f-86ea-678abd676a7f.png)

**_Print(Obj) calls str() this calls repr()_**

If str() is not defined then calling print(Obj) it calls repr(). If defined then it calls the corresponding method.

![image](https://user-images.githubusercontent.com/69865283/197344588-77aa4359-4b83-428c-8b1c-b84e960bf593.png)


![image](https://user-images.githubusercontent.com/69865283/197344690-056b0b7c-abf5-46f5-b242-f4f850079bb9.png)

![image](https://user-images.githubusercontent.com/69865283/197344738-3305e250-c20b-40e2-9b3b-9159a6d2170b.png)

## \_\_format\_\_

![image](https://user-images.githubusercontent.com/69865283/197344893-4239f5b0-579c-4a99-b4f7-05d77dbaa406.png)

![image](https://user-images.githubusercontent.com/69865283/197344993-211c17cf-d0a3-44de-b539-a5a3175815c3.png)

![image](https://user-images.githubusercontent.com/69865283/197345133-89134b3c-4e72-4cbc-982f-879fefeb350c.png)

![image](https://user-images.githubusercontent.com/69865283/197345163-dab4c6b4-3ef9-46fe-9df3-1ad07585b21d.png)

## ascii()

![image](https://user-images.githubusercontent.com/69865283/197345317-25968f14-e404-4cf4-9460-fac62c173689.png)

![image](https://user-images.githubusercontent.com/69865283/197345345-36c5aae7-e969-49c4-b5bb-ccb367005efe.png)

## ord()

Python ord() and chr() are built-in functions. They are used to convert a character to an int and vice versa. Python ord() and chr() functions are exactly opposite of each other.

![image](https://user-images.githubusercontent.com/69865283/197345372-5ed9e2e5-f5c1-473e-800a-e4505a04e7f9.png)

![image](https://user-images.githubusercontent.com/69865283/197345394-8c891369-ba86-42a9-a79b-ba6f757f9fb5.png)

## chr()

![image](https://user-images.githubusercontent.com/69865283/197345404-98bb239a-94dd-43bf-b3bd-175f44d5d85f.png)

![image](https://user-images.githubusercontent.com/69865283/197345426-5d9e3e2c-39ba-4468-b567-8c2d32e306ce.png)

![image](https://user-images.githubusercontent.com/69865283/197345921-64b66a2d-7cf7-4e28-9620-e6c57902113c.png)

# float

![image](https://user-images.githubusercontent.com/69865283/197346069-eb70e4d7-a8a1-491c-83a4-817510bb8e3a.png)

![image](https://user-images.githubusercontent.com/69865283/197346121-e48b3c44-0570-4b5b-b7dc-934a0cc0bc38.png)

![image](https://user-images.githubusercontent.com/69865283/197346142-8a4ddb7c-96d5-422f-917b-edac5e767a3b.png)

Python float types can fail at many times due to precisions.

![image](https://user-images.githubusercontent.com/69865283/197346320-17a580c1-249c-44bb-91c7-f885db28971a.png)

![image](https://user-images.githubusercontent.com/69865283/197346333-96530703-4ddd-40ca-b693-0ca8c534c178.png)

# decimal

We can use decimal library to over come the issue faced by the Python float.

![image](https://user-images.githubusercontent.com/69865283/197347938-7468c794-c97f-49e6-bbc6-a9e72055fa5e.png)

![image](https://user-images.githubusercontent.com/69865283/197348163-491fe9d9-9c1b-4b27-b457-691cd901c069.png)

**The reason for the issue in Decimal(x)-Decimal(y) is that in Python the base 10, 0.8 value can't be exactly represented in base 2**

So it is always recommended to use the quote literals to avoid this.

![image](https://user-images.githubusercontent.com/69865283/197348264-66c26729-3dfb-4dab-8cc5-174915630588.png)

![image](https://user-images.githubusercontent.com/69865283/197348457-97014ce8-b486-4d6a-9c7d-e225b63f4f18.png)

![image](https://user-images.githubusercontent.com/69865283/197348511-b63511cc-91cf-422f-83f3-e4be0410cb08.png)

![image](https://user-images.githubusercontent.com/69865283/197348577-b57ba347-289e-4dd5-a9b4-f4835e3db20b.png)


![image](https://user-images.githubusercontent.com/69865283/197348779-baa9a2c7-edb8-4730-bfe7-8b4d446a030e.png)

# abs()

The abs() function returns the absolute value of the specified number.

![image](https://user-images.githubusercontent.com/69865283/197349008-17f8eb9a-b945-4dc6-8dd2-abe2cf9ff628.png)

# round()

![image](https://user-images.githubusercontent.com/69865283/197349026-feb92584-551c-4716-a927-884aa0ae7643.png)

![image](https://user-images.githubusercontent.com/69865283/197349069-907e00c5-8398-471c-a53c-06c938dd60a5.png)


# bin() oct() int() hex()

![image](https://user-images.githubusercontent.com/69865283/197349233-b10ebc1f-1005-42a6-95de-6aaf91874972.png)

![image](https://user-images.githubusercontent.com/69865283/197349376-31c99679-6a73-4598-a683-aed66d12e31f.png)

# map()

The map() function executes a specified function for each item in an iterable. The item is sent to the function as a parameter.

```map(function, iterables)```

![image](https://user-images.githubusercontent.com/69865283/197369887-f379de3a-20a7-4cc7-8f27-3ce26deb369c.png)

![image](https://user-images.githubusercontent.com/69865283/197369995-93749057-fd86-4de5-97ae-a418df80c864.png)

![image](https://user-images.githubusercontent.com/69865283/197370034-082bedb2-1dd2-4b25-b0c3-d9727e8029e8.png)

![image](https://user-images.githubusercontent.com/69865283/197370056-9f938b7c-5649-43ba-a2cd-2100ea3cfb5f.png)

Map sequence terminated when one of the given sequence ends. In other words, the output of the map is the sequence whose len is equal to the smallest len of the input sequence.


# filter()

The filter() function returns an iterator were the items are filtered through a function to test if the item is accepted or not.

```filter(function, iterable)```

![image](https://user-images.githubusercontent.com/69865283/197370148-b244900d-22d3-420a-9454-04e136ddf103.png)

![image](https://user-images.githubusercontent.com/69865283/197370176-713cfae3-11b6-456c-9616-bcaad5bb1d23.png)


# reduce()

```functools.reduce(function, iterable)```

- The first argument in reduce() is a function. This function will be applied to all the elements in an iterable in a cumulative manner to compute the result.

- The second argument is iterable. Iterables are those python objects that can be iterated/looped over, includes like lists, tuples, sets, dictionaries, generators, iterator, etc.

![image](https://user-images.githubusercontent.com/69865283/197370216-bd0a7812-6ce3-4872-a66a-42dfe7adb1db.png)

In other words, reduce will reduce to sequence to the single value. 

Ex: if we have list of numbers and if we pass the list to the reduce function that maps it to another fucntion so in the end the list is reduced to the single value as the ouptu of reduce.

![image](https://user-images.githubusercontent.com/69865283/197371367-ac3c703e-14b3-4d95-b3ef-7c624e14e6a0.png)

# Multiple Inheritance

![image](https://user-images.githubusercontent.com/69865283/197376099-9358bb8c-2021-4522-9659-768db4fcd118.png)

Here Base1 class ```__init__``` is called since it was the first preference while inheriting.

![image](https://user-images.githubusercontent.com/69865283/197376356-3ac5c3dd-bbd3-42a0-a1f5-fc1da0b37ef0.png)

## Method Resolution Order

![image](https://user-images.githubusercontent.com/69865283/197376421-c33846ed-a5e4-4d3d-8ab5-be8a87ec4de7.png)

![image](https://user-images.githubusercontent.com/69865283/197376679-12be7c08-3d38-48e9-8c43-02bdf1634eab.png)

![image](https://user-images.githubusercontent.com/69865283/197376773-5bcff204-2c95-4f47-84b5-99ca55da069b.png)

MRO has some rules,

Here since the Class B and C inherits A, A has to come first before B for the Class D.

![image](https://user-images.githubusercontent.com/69865283/197376897-9cdfa8cf-a95a-47f3-8a17-0777be3f7bbc.png)

# super()

![image](https://user-images.githubusercontent.com/69865283/197376987-5418aff3-3889-4ee6-ba4b-657975785faa.png)

![image](https://user-images.githubusercontent.com/69865283/197377028-613019f4-0304-439a-8c9a-1922888505d5.png)

![image](https://user-images.githubusercontent.com/69865283/197377053-8865c6a6-1e65-4d30-8926-84a4612ad90a.png)

## class bound proxy

![image](https://user-images.githubusercontent.com/69865283/197377063-9078374d-b184-4cc8-81a8-d8c30d82ff42.png)

![image](https://user-images.githubusercontent.com/69865283/197377075-c7ec4f37-8919-4c13-8a5e-bb90be4c7d9e.png)

## instance bound proxy

![image](https://user-images.githubusercontent.com/69865283/197377119-36b57964-fce1-42dc-8c0f-14f73fcda113.png)

![image](https://user-images.githubusercontent.com/69865283/197377131-db1be636-8f52-4cf9-a148-9980aa4c275a.png)

super() alone in the instance methods and class methods

![image](https://user-images.githubusercontent.com/69865283/197377213-5ac08afe-127a-46ab-8104-1c14ab45beb3.png)

![image](https://user-images.githubusercontent.com/69865283/197377247-cfe62050-5fc0-4690-80b7-74024449d4c4.png)

then,

![image](https://user-images.githubusercontent.com/69865283/197377297-715ae215-44c7-4c76-a70e-404f336de1ec.png)

# Collection Protocol

![image](https://user-images.githubusercontent.com/69865283/197378794-6413ef2b-99a3-48ca-9473-1ab515695257.png)

[Ref](https://docs.python.org/3/library/abc.html)

[ABC](https://peps.python.org/pep-3119/)

# Exception

[Exception Hierarchy](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)

To handle the KeyError and IndexError we could use LookupError. Becasue both the KeyError and IndexError inheirts the LookupError.

![image](https://user-images.githubusercontent.com/69865283/197384402-2a7f718d-9b9e-43eb-8c69-6f7d202fff60.png)


## e.args

![image](https://user-images.githubusercontent.com/69865283/197384747-e453356e-04f1-498f-b502-b2eae6679619.png)

## our custom Exception

![image](https://user-images.githubusercontent.com/69865283/197384857-06424d94-235d-4acd-9e69-d400c607a007.png)

Custom Exception class with the overriding some methods.

![image](https://user-images.githubusercontent.com/69865283/197384935-535f5f2b-2ac9-4ac0-ab14-eefe14f0498e.png)

## raise Error() from e

![image](https://user-images.githubusercontent.com/69865283/197385187-f3dffa58-b7ab-4e26-ae9d-6df948393533.png)

# Assertion

![image](https://user-images.githubusercontent.com/69865283/197385370-57306bce-d7b5-48bb-9cd3-ef4ea59f0a5a.png)


![image](https://user-images.githubusercontent.com/69865283/197385388-1d2f0830-57cb-4c34-92e2-f20af5686281.png)

# Context manager

A context manager usually takes care of setting up some resource, e.g. opening a connection, and automatically handles the clean up when we are done with it.

> Simply, the Context manager does the setup and teardown parts.(enter and exit)

[PEP](https://peps.python.org/pep-0343/)

Backend code of the Context manager

![image](https://user-images.githubusercontent.com/69865283/197387428-59ccbfe1-5736-46e9-9859-c83df3c6b60e.png)


![image](https://user-images.githubusercontent.com/69865283/197386020-105429e6-018b-49f5-990c-e4e8630954da.png)

![image](https://user-images.githubusercontent.com/69865283/197386405-50a1a41f-59df-4c68-a8fb-b951093066f6.png)

## context manager protocol

![image](https://user-images.githubusercontent.com/69865283/197386475-06db75db-eac2-4dee-8bd1-e7c0ea4b58d5.png)

![image](https://user-images.githubusercontent.com/69865283/197386566-fec1edaa-afe2-4221-9225-dc655003e0f9.png)

## custom Context manager class

![image](https://user-images.githubusercontent.com/69865283/197386839-8ef0e22a-46b7-457d-909a-6252ec5fbb18.png)

![image](https://user-images.githubusercontent.com/69865283/197386871-9727a012-f90b-42fc-8e06-e76c13f88dc4.png)

## enter()

![image](https://user-images.githubusercontent.com/69865283/197386904-1a6c529c-39f8-4bb2-a2c7-1afa474feb07.png)

## exit()

![image](https://user-images.githubusercontent.com/69865283/197386944-1e35818a-6f7e-4ae0-a25e-8aff88e56ff7.png)

![image](https://user-images.githubusercontent.com/69865283/197386968-57c6f7d1-96ab-4c6e-a248-be49c3c3c2eb.png)

![image](https://user-images.githubusercontent.com/69865283/197387065-65aa376f-75a5-452a-8aa4-6ee1b87a4b86.png)

The Exception is not propagated outside the with statement if the exit returns True.

![image](https://user-images.githubusercontent.com/69865283/197387106-dd698e15-f81a-4532-917c-913811721d55.png)


# contextlib

![image](https://user-images.githubusercontent.com/69865283/197387571-2b570bc1-aef0-42ad-b4c5-6aea589141d0.png)

contextlib.contextmanager a decorator you can use to create new context managers.

The function shloud **yield** should not return

![image](https://user-images.githubusercontent.com/69865283/197387720-b69ca1a9-4427-44cf-8a6c-ba2dbc1ded78.png)


![image](https://user-images.githubusercontent.com/69865283/197388148-7a45cd46-0780-4b96-8b38-f32b21081561.png)

# Deque

A **deque** (short for "double-ended queue") in Python is a data structure that allows fast and efficient addition and removal of elements from both ends (front and back). It is implemented in Python's `collections` module as `collections.deque`.

Key Features of a Deque
- **Efficient Operations**: Unlike lists, which have \(O(n)\) time complexity for inserting or deleting elements at the beginning, deques provide \(O(1)\) time complexity for such operations.
- **Thread-Safe**: Deques are thread-safe, making them suitable for multi-threaded applications.
- **Dynamic Size**: Unlike fixed-size arrays, a deque can grow or shrink dynamically.

Importing Deque
```python
from collections import deque
```

Common Operations
1. **Creating a Deque**
   ```python
   d = deque()  # Creates an empty deque
   d = deque([1, 2, 3])  # Creates a deque with initial elements
   ```

2. **Adding Elements**
   - **Append to the right**:
     ```python
     d.append(4)  # Adds 4 to the right end
     ```
   - **Append to the left**:
     ```python
     d.appendleft(0)  # Adds 0 to the left end
     ```

3. **Removing Elements**
   - **Remove from the right**:
     ```python
     d.pop()  # Removes and returns the rightmost element
     ```
   - **Remove from the left**:
     ```python
     d.popleft()  # Removes and returns the leftmost element
     ```

4. **Accessing Elements**
   You can access elements like a list:
   ```python
   print(d[0])  # Access the first element
   print(d[-1])  # Access the last element
   ```

5. **Rotating Elements**
   Rotates the deque elements by a specified number of steps:
   ```python
   d.rotate(1)  # Rotates right by 1 step. Default d.rotate()
   d.rotate(-1)  # Rotates left by 1 step
   ```

6. **Checking Length**
   ```python
   print(len(d))  # Returns the number of elements
   ```

7. **Clearing All Elements**
   ```python
   d.clear()  # Removes all elements from the deque
   ```

Example Usage
```python
from collections import deque

# Initialize deque
d = deque([1, 2, 3])

# Add elements
d.append(4)
d.appendleft(0)

# Remove elements
d.pop()
d.popleft()

# Rotate elements
d.rotate(1)

# Print deque
print(d)  # Output: deque([3, 1, 2])
```

```python
from collections import deque

l = ['1', '2', '3', '4']
d = deque(l)
print(d)

print('Extend')
d.extend(['5', '6'])
print(d)

print('Extendleft')
d.extendleft(['0', '-1',  '-2']) # extendleft will reverse and then extend to the left of the deck
print(d)
```
Output
```
deque(['1', '2', '3', '4'])
Extend
deque(['1', '2', '3', '4', '5', '6'])
Extendleft
deque(['-2', '-1', '0', '1', '2', '3', '4', '5', '6'])
```


Applications of Deques
- **Queue and Stack Operations**: Since a deque supports operations at both ends, it can be used as a queue (FIFO) or a stack (LIFO).
- **Sliding Window Problems**: Deques are efficient for handling problems that involve maintaining a window of elements.
- **Breadth-First Search (BFS)**: In graph algorithms, a deque can be used for efficient level-order traversal.

Deques are versatile and ideal for scenarios where frequent additions and deletions from both ends are required.


[Python Source](https://docs.python.org/3/library/collections.html#collections.deque)

Thus, the **pop() operation still causes it to act like a stack**, just as it would have as a list. To make it act like a **queue, use the popleft()** command. Deques are made to support both behaviors, and this way the pop() function is consistent across data structures. In order to make the deque act like a queue, you must use the functions that correspond to queues. So, replace pop() with popleft() in your second example, and you should see the FIFO behavior that you expect.

Deques also support a max length, which means when you add objects to the deque greater than the maxlength, it will "drop" a number of objects off the opposite end to maintain its max size.


# Queue - FIFO

A **Queue** in Python is a data structure that follows the **FIFO (First In, First Out)** principle. This means that elements are added to the back (rear) of the queue and removed from the front.

Python provides multiple ways to implement queues:

---

**1. Using `queue.Queue`**
The `queue` module provides a thread-safe implementation of queues.

Import and Initialization
```python
from queue import Queue

q = Queue(maxsize=5)  # maxsize is optional; default is infinite.
```

Common Operations
- **Adding Elements**: `put()` adds an element to the queue.
  ```python
  q.put(1)  # Adds 1 to the queue
  ```
- **Removing Elements**: `get()` removes and returns the front element.
  ```python
  item = q.get()  # Removes and returns the first element
  ```
- **Checking Queue Size**:
  ```python
  print(q.qsize())  # Returns the current number of elements
  ```
- **Check if Queue is Full or Empty**:
  ```python
  print(q.full())   # Returns True if full
  print(q.empty())  # Returns True if empty
  ```

Example
```python
from queue import Queue

q = Queue(maxsize=3)

q.put(10)
q.put(20)
q.put(30)

print(q.get())  # Output: 10
print(q.get())  # Output: 20
```

---

**2. Using `collections.deque`**
The `deque` from the `collections` module can also be used as a queue. It is faster but not thread-safe.

Import and Initialization
```python
from collections import deque

q = deque()
```

Common Operations
- **Adding Elements**:
  ```python
  q.append(1)  # Adds 1 to the rear
  ```
- **Removing Elements**:
  ```python
  q.popleft()  # Removes and returns the front element
  ```

Example
```python
from collections import deque

q = deque()

q.append(10)
q.append(20)
q.append(30)

print(q.popleft())  # Output: 10
print(q.popleft())  # Output: 20
```

---

**3. Using `queue.LifoQueue` for Stack-like Queues**
The `queue` module also provides `LifoQueue` for **LIFO (Last In, First Out)** queues.

Import and Initialization
```python
from queue import LifoQueue

stack = LifoQueue()
```

Common Operations
- Use `put()` and `get()` as with a regular queue, but elements are added and removed from the same end.

---

**4. Using a Simple Python List**
Although not ideal for performance-critical applications, a list can mimic a queue:

Example
```python
q = []

# Adding elements
q.append(10)
q.append(20)

# Removing elements
print(q.pop(0))  # Removes and returns the first element (FIFO)
print(q.pop(0))
```

**Drawback**: Removing elements from the front of a list is \(O(n)\) because all subsequent elements must be shifted.

---

Choosing the Right Queue
- **For thread-safe operations**: Use `queue.Queue`.
- **For performance**: Use `collections.deque`.
- **For simple applications**: A list may suffice.

Queues are essential for managing tasks, implementing algorithms (e.g., BFS), or handling resources in a controlled manner.


---

# Stack - LIFO

<html>
<body>
<!--StartFragment--><html><head></head><body><p>A <strong>stack</strong> is a data structure that follows the <strong>LIFO (Last In, First Out)</strong> principle, where the last element added is the first to be removed. Python does not have a built-in stack data type, but you can implement stacks using various methods.</p>
<hr>
<h3><strong>1. Using a List</strong></h3>
<p>Python lists can be used to implement a stack, as they support append and pop operations.</p>
<h4>Common Operations</h4>
<ul>
<li><strong>Push</strong>: Add an element to the top of the stack using <code inline="">append()</code>.</li>
<li><strong>Pop</strong>: Remove and return the top element using <code inline="">pop()</code>.</li>
<li><strong>Peek</strong>: Access the top element without removing it (using indexing).</li>
<li><strong>Check if Empty</strong>: Use <code inline="">len()</code> to check if the stack is empty.</li>
</ul>
<h4>Example</h4>
<pre><code class="language-python">stack = []

# Push elements
stack.append(1)
stack.append(2)
stack.append(3)

# Peek at the top element
print(stack[-1])  # Output: 3

# Pop elements
print(stack.pop())  # Output: 3
print(stack.pop())  # Output: 2

# Check if the stack is empty
print(len(stack) == 0)  # Output: False
</code></pre>
<p><strong>Drawback</strong>: Lists are not ideal for large-scale stack operations because they allocate extra memory and resizing may affect performance.</p>
<hr>
<h3><strong>2. Using <code inline="">collections.deque</code></strong></h3>
<p>The <code inline="">deque</code> (double-ended queue) in the <code inline="">collections</code> module is a better option for implementing a stack due to its optimized memory and performance.</p>
<h4>Import and Initialization</h4>
<pre><code class="language-python">from collections import deque

stack = deque()
</code></pre>
<h4>Common Operations</h4>
<ul>
<li><strong>Push</strong>: Use <code inline="">append()</code> to add an element to the top.</li>
<li><strong>Pop</strong>: Use <code inline="">pop()</code> to remove the top element.</li>
<li><strong>Peek</strong>: Use indexing to access the top element.</li>
</ul>
<h4>Example</h4>
<pre><code class="language-python">from collections import deque

stack = deque()

# Push elements
stack.append(1)
stack.append(2)
stack.append(3)

# Peek at the top element
print(stack[-1])  # Output: 3

# Pop elements
print(stack.pop())  # Output: 3
print(stack.pop())  # Output: 2

# Check if the stack is empty
print(len(stack) == 0)  # Output: False
</code></pre>
<p><strong>Advantage</strong>: Deques are more memory-efficient and faster for stack operations.</p>
<hr>
<h3><strong>3. Using <code inline="">queue.LifoQueue</code></strong></h3>
<p>The <code inline="">queue</code> module in Python provides a thread-safe implementation of a stack using <code inline="">LifoQueue</code>.</p>
<h4>Import and Initialization</h4>
<pre><code class="language-python">from queue import LifoQueue

stack = LifoQueue(maxsize=5)  # maxsize is optional
</code></pre>
<h4>Common Operations</h4>
<ul>
<li><strong>Push</strong>: Use <code inline="">put()</code> to add an element to the stack.</li>
<li><strong>Pop</strong>: Use <code inline="">get()</code> to remove the top element.</li>
<li><strong>Check if Full/Empty</strong>:
<pre><code class="language-python">print(stack.full())   # Returns True if full
print(stack.empty())  # Returns True if empty
</code></pre>
</li>
</ul>
<h4>Example</h4>
<pre><code class="language-python">from queue import LifoQueue

stack = LifoQueue()

# Push elements
stack.put(1)
stack.put(2)
stack.put(3)

# Pop elements
print(stack.get())  # Output: 3
print(stack.get())  # Output: 2

# Check if the stack is empty
print(stack.empty())  # Output: False
</code></pre>
<p><strong>Advantage</strong>: This is thread-safe but slightly slower than <code inline="">deque</code> due to locking mechanisms.</p>
<hr>
<h3>Comparison of Methods</h3>

Method | Use Case | Performance | Thread-Safe
-- | -- | -- | --
List | Small-scale, non-threaded applications | Moderate | No
deque | Performance-critical, non-threaded stack | Excellent | No
LifoQueue | Thread-safe stack operations | Good | Yes


<p>For most applications, <strong><code inline="">deque</code></strong> is the recommended choice due to its speed and simplicity. Use <code inline="">LifoQueue</code> for multi-threaded environments.</p></body></html><!--EndFragment-->
</body>
</html>


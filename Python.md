# Boolean type conversion

## int(Boolean)
![image](https://user-images.githubusercontent.com/69865283/197210603-6b51e622-5782-4919-9d5f-9545bf10cff1.png)

## float(Boolean)

![image](https://user-images.githubusercontent.com/69865283/197210793-59a96f8a-0d5b-4d6c-b608-9c25ad47db6b.png)

## list(Boolean)
![image](https://user-images.githubusercontent.com/69865283/197211220-13390936-90b6-411e-8d69-d4a387fd2952.png)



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


# str() repr()

## \_\_repr\_\_

![image](https://user-images.githubusercontent.com/69865283/197209543-b2e1a8e1-49f1-4793-91a9-245bd4dd2c19.png)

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




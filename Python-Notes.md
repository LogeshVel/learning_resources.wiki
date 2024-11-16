# To compare numbers

## isclose()
With the absolute tolerence we can change the +- value and compare how close the numbers are

**abs_tol** is value based 

![image](https://github.com/user-attachments/assets/1a0d50e7-c270-4cec-a6f7-30fb2393ce2c)

With the relative tolerance we say that this much percentage tolernce is allowed above that its False.

**rel_tol** is percentage based
![image](https://github.com/user-attachments/assets/a04e7d3d-1481-4bb6-a7e2-cbdbb0e1ee03)

![image](https://github.com/user-attachments/assets/4b019136-06ed-4eaa-b0ff-678f9bccb813)

# Don't loop and modify

![image](https://github.com/user-attachments/assets/2be47d53-3b81-4069-b5b8-ce588891d30d)

![image](https://github.com/user-attachments/assets/41a3c4ab-4ba2-4676-a5cd-83010b934ae1)

**The looping is based on the index so if any modification happens to the list while looping it will affect the loops.**

# Private or Name mangling

[Resource link](https://docs.python.org/3/reference/expressions.html#private-name-mangling)

[Python Class - Doc](https://docs.python.org/3/tutorial/classes.html)

Variable named with ```__``` double underscore in the beginning is only accessbile with that name inside that class only. Not even the subclass or the class object can access them. The only other it can be accessed it via the manled name.

```_ClassName__varname```

The reason for using the double underscore

- To make that variable only accessible inside the class alone
- To avoid the name clashes while doing the multiple inheritances

![image](https://github.com/user-attachments/assets/b6e37b1a-3154-49f6-b5ae-59c82f991a2a)

![image](https://github.com/user-attachments/assets/b7efeb08-39ff-45b7-98ab-5949d853ba8b)


## Single and Double underscore

### Single

- To name it as protected.
- Accessible inside the class, sub class, using objects and class
- Just the hint to dev that its for internal purpose but not enforce.
- import * won't import the var or func or class starts with _.


### Double

- Double underscore is for private
- Accessible directly inside the class
- Name mangling to prevent clash.
- Can be accessed using the mangled name


# import *

When you use the import * syntax, Python looks for an __all__ list in the module. This list specifies the names of objects that should be imported when the * is used. If __all__ is not defined, Python will import everything that doesn't start with an underscore (_), but will skip items that begin with a single underscore.

Here's a breakdown:
Without __all__ defined:

Python will import all variables, functions, or classes that do not start with an underscore.
It will skip variables or methods that start with a single underscore (e.g., _internal_var, _helper_function, etc.).
With __all__ defined:

Python will import only the names explicitly listed in the __all__ list, regardless of whether they start with an underscore or not.









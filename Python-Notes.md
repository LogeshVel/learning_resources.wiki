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

# eval()

The eval() function in Python evaluates a string as a Python expression and returns the result of that evaluation.
```python
(function) def eval(
    source: str | ReadableBuffer | CodeType,
    globals: dict[str, Any] | None = None,
    locals: Mapping[str, object] | None = None,
    /
) -> Any
```

Evaluate the given source in the context of globals and locals.

- The source may be a string representing a Python expression
or a code object as returned by compile().
- The globals must be a dictionary and locals can be any mapping,
defaulting to the current globals and locals.
- If only globals is given, locals defaults to it.


```python
x = 10
result = eval("x + 5")  # result will be 15
```

## Why Do We Need eval()?

eval() can be useful in situations where:

- Dynamic Evaluation: You need to execute Python code that's constructed as a string at runtime.
Example: In interactive interpreters or applications where users can provide input that needs to be evaluated.
- Flexible Logic: It allows dynamic expression parsing and computation without hardcoding all possible cases.
Example: Custom formula calculations or user-defined mathematical expressions in applications.
- Shortcuts for Prototyping: It can simplify certain dynamic code requirements during the prototyping phase.

## Risks and Considerations
eval() can be extremely dangerous if not used carefully, especially with untrusted input, due to the following reasons:

- Security Vulnerability: It can execute arbitrary code, leading to severe consequences like data leaks or system compromise.
```python
eval("__import__('os').system('rm -rf /')")  # Example of malicious code.
```
- Unintended Side Effects: It can alter program state, delete files, or perform unintended operations.
- Performance Overhead: Parsing and executing strings dynamically is slower than native code execution.

## Example of Safe eval() Usage
```python
allowed_globals = {"__builtins__": None}
allowed_locals = {"x": 10, "y": 20}

expression = "x + y"
try:
    result = eval(expression, allowed_globals, allowed_locals)
    print(result)  # Output: 30
except Exception as e:
    print(f"Error: {e}")
```

### Use Alternatives When Possible

Use ast.literal_eval() for evaluating strings containing only literals (numbers, strings, tuples, lists, etc.). It is safer than eval().

```python
import ast
result = ast.literal_eval("[1, 2, 3]")  # Safely evaluates a list literal.
```

# exec()

The exec() function in Python dynamically executes Python code. Unlike eval(), which evaluates a single expression, exec() can execute entire blocks of code, including statements, definitions, loops, and imports.

```python
(function) def exec(
    source: str | ReadableBuffer | CodeType,
    globals: dict[str, Any] | None = None,
    locals: Mapping[str, object] | None = None,
    /,
    *,
    closure: tuple[CellType, ...] | None = None
) -> None
```

Execute the given source in the context of globals and locals.

- The source may be a string representing one or more Python statements
or a code object as returned by compile().
- The globals must be a dictionary and locals can be any mapping,
defaulting to the current globals and locals.
- If only globals is given, locals defaults to it.
- The closure must be a tuple of cellvars, and can only be used
when source is a code object requiring exactly that many cellvars.

```python
code = """
x = 10
y = 20
result = x + y
"""
exec(code)
print(result)  # Output: 30
```

## Why Do We Need exec()?
exec() is useful in situations where:

- Dynamic Code Execution: You need to run dynamically generated or loaded Python code.
Example: Executing a Python script stored in a database or user-provided script.
- Flexible Program Design: It enables execution of Python code defined outside the program at runtime.
Example: Plugins or runtime scripting for applications.
- Prototyping and Testing: Allows for quick testing of dynamically generated Python code.

## Best Practices for Using exec()

- Avoid Untrusted Input: Never pass unvalidated user input to ```exec()```.
- Use a Restricted Environment: Limit access to sensitive resources using controlled ```globals``` and ```locals```. Disable built-in functions by passing ```{"__builtins__": None}```.

## Limitations of exec()

- Lack of Isolation: Code executed with exec() runs in the same interpreter, affecting or being affected by global and local states.

- Complexity in Debugging: Tracing errors and bugs in dynamically executed code can be challenging.

- Performance: exec() incurs runtime overhead and is generally slower than pre-compiled or static code. 

- No Return Value: Unlike ```eval()```, which returns the result of the expression, ```exec()``` returns ```None```. Any results must be extracted via the ```locals``` or ```globals``` dictionaries.

## How to Overcome the Limitations

- Restricted Execution Environment: Use restricted globals and locals to control variable and resource access.

- Compile for Validation: Use compile() to pre-compile code for syntax validation before executing.

```python
code = """
x = 10
y = 20
result = x + y
"""
compiled_code = compile(code, '<string>', 'exec')
exec(compiled_code)
print(result)  # Output: 30
```

## Safe Example of exec() Usage

```python
safe_globals = {"__builtins__": None}
safe_locals = {"x": 10, "y": 20}

code = """
result = x + y
"""
try:
    exec(code, safe_globals, safe_locals)
    print(safe_locals["result"])  # Output: 30
except Exception as e:
    print(f"Error: {e}")
```

## When to Use exec() vs eval()

### Use eval() when:

You need to evaluate a single Python expression and return its value.
Example: ```result = eval("x + y", {"x": 10, "y": 20})```

### Use exec() when:

You need to execute more complex or multi-line Python code, such as loops, function definitions, or imports.

```python
code = """
def greet():
    return "Hello, World!"
message = greet()
"""
exec(code)
print(message)  # Output: Hello, World!
```
Both functions should be used cautiously and only when necessary, with a strong emphasis on security and input validation.


# Default Behavior of Equality Comparison (==) Without __eq__

When two instances of a class are compared using the equality operator (```==```) and the class does not implement the ```__eq__``` method, Python falls back to the default behavior inherited from the object class. Here's what happens:

- Identity Comparison:

By default, ```==``` checks whether the two instances are the same object in memory. This is equivalent to using the ```is``` operator.
If the two instances have the same memory address (i.e., they are the same object), the comparison returns True. Otherwise, it returns False.

- No Attribute-Based Comparison:

Python does not compare the attributes of the instances unless ```__eq__``` is explicitly implemented.

- Fallback to is:

Essentially, without a custom ```__eq__```, ```a == b``` is the same as ```a is b```.

```python
class MyClass:
    pass

obj1 = MyClass()
obj2 = MyClass()

# Comparing two different instances
print(obj1 == obj2)  # Output: False (default is identity comparison)

# Assigning one reference to another
obj3 = obj1
print(obj1 == obj3)  # Output: True (same object in memory)
```

## How to Customize Equality Behavior

To customize equality comparison, you can implement the __eq__ method in your class. This allows you to define specific rules for comparing instances based on their attributes or other logic.

```python
class MyClass:
    def __init__(self, value):
        self.value = value

    def __eq__(self, other):
        if isinstance(other, MyClass):
            return self.value == other.value
        return False

obj1 = MyClass(10)
obj2 = MyClass(10)
obj3 = MyClass(20)

print(obj1 == obj2)  # Output: True (values are equal)
print(obj1 == obj3)  # Output: False (values are different)
```

### Key Points to Remember

- Default Behavior:

Without ```__eq__```, ```== ```checks for object identity (whether they are the same object in memory).
This is equivalent to ```a is b```.

- Customizing Comparison:

Implementing ```__eq__``` allows you to define equality based on attributes or logic.

- Implementation Best Practices:

Ensure ```__eq__``` handles comparisons with objects of other types gracefully.
Typically, you should implement ```__eq__``` alongside ```__hash__``` if instances of the class are to be used as dictionary keys or in sets. This ensures consistent behavior.


























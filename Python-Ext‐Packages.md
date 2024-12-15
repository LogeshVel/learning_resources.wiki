# mypy

**Mypy** is a static type checker for Python. It allows developers to add type annotations to their Python code, making the codebase easier to understand, maintain, and debug. Mypy checks the types at **compile time**, not at runtime, ensuring that potential type errors are caught early.

---

**How to Use Mypy**

1. **Install Mypy:**
   ```bash
   pip install mypy
   ```

2. **Add Type Annotations:**
   ```python
   def greet(name: str) -> str:
       return f"Hello, {name}"
   ```

3. **Run Mypy:**
   ```bash
   mypy script.py
   ```

---

**Type Annotations Syntax:**

- **Variables:**
  ```python
  age: int = 25
  name: str = "Alice"
  is_active: bool = True
  ```

- **Function Annotations:**
  ```python
  def add(a: int, b: int) -> int:
      return a + b
  ```

- **Optional Types:**
  ```python
  from typing import Optional

  def get_user(user_id: int) -> Optional[str]:
      if user_id == 1:
          return "Alice"
      return None
  ```

- **Lists, Tuples, and Dicts:**
  ```python
  from typing import List, Tuple, Dict

  names: List[str] = ["Alice", "Bob"]
  point: Tuple[int, int] = (10, 20)
  user_data: Dict[str, int] = {"age": 30}
  ```

---

**Why Use Mypy?**
- **Early Error Detection:** Catches potential bugs before runtime.
- **Code Clarity:** Type annotations serve as documentation.
- **Refactoring Safety:** Easier to maintain and refactor codebases.

---

When you run `mypy script.py`, Mypy checks your Python file (`script.py`) for type correctness based on the type annotations you provided. Here's what the output might look like, depending on the state of your code:

---

**1. No Type Errors (Success Case)**
```bash
Success: no issues found in 1 source file
```
**Explanation:**  
This means Mypy found no type-related issues in your file. The code complies with all the type hints and annotations provided.

---

**2. Type Errors Found**
Example Code (`script.py`):
```python
def add(a: int, b: int) -> int:
    return a + b

result = add(10, "20")  # Incorrect argument type
```

Running Mypy:
```bash
mypy script.py
```

**Output:**
```bash
script.py:4: error: Argument 2 to "add" has incompatible type "str"; expected "int"
Found 1 error in 1 file (checked 1 source file)
```

**Explanation:**  
- **`script.py:4`** - The file and line number where the issue occurred.  
- **`Argument 2 to "add"`** - Describes the problematic argument.  
- **`incompatible type "str"; expected "int"`** - Indicates that a `str` was passed, while an `int` was expected based on the function signature.  

---

**3. Multiple Errors**
If multiple issues exist, Mypy lists them one by one:

```bash
script.py:3: error: Argument 1 to "add" has incompatible type "str"; expected "int"
script.py:4: error: Incompatible return value type (got "str", expected "int")
Found 2 errors in 1 file (checked 1 source file)
```

---

**4. Warnings and Additional Info**
If you enable more strict options like `--strict`, Mypy provides detailed warnings such as:  
- Missing type hints (`--disallow-untyped-defs`)
- Return types not matching
- Incompatible operations

---

**Common Command-Line Options**
- **`--strict`**: Enables strict type checking.
- **`--ignore-missing-imports`**: Ignores errors related to missing module type hints.
- **`--check-untyped-defs`**: Checks code even when functions lack type annotations.

---

# pylint

**Pylint** is a popular static code analysis tool for Python that checks your code against the **PEP 8** style guide and best practices. It helps identify potential issues such as code smells, logical errors, and violations of coding standards.

---

**How to Install Pylint**
```bash
pip install pylint
```

---

**Running Pylint**
```bash
pylint script.py
```

---

**Pylint Output Breakdown**
When you run Pylint, it generates a detailed report, assigning scores and showing errors, warnings, and suggestions.

---

**Example: Basic Python Script (`script.py`)**
```python
# script.py

def greet(name):
    print(f"Hello, {name}")

greet("Alice")
```

---

**Running Pylint:**
```bash
pylint script.py
```

---

**Sample Output:**
```
************* Module script
script.py:1:0: C0114: Missing module docstring (missing-module-docstring)
script.py:3:0: C0116: Missing function or method docstring (missing-function-docstring)
script.py:3:16: W0613: Unused argument 'name' (unused-argument)

--------------------------------------------------------------------
Your code has been rated at 7.50/10 (previous run: 8.33/10, -0.83)
```

---

**Understanding the Output:**
1. **C0114 - Missing module docstring:**  
   No top-level documentation provided for the module (`script.py`).
   
2. **C0116 - Missing function docstring:**  
   The function `greet` lacks a docstring explaining what it does.
   
3. **W0613 - Unused argument:**  
   The argument `name` is not used in the function.

4. **Code Rating:**  
   The rating (e.g., **7.50/10**) reflects code quality. A perfect score is **10/10**.

---

**Pylint Message Categories:**
| Code | Category  | Description               |
|------|------------|----------------------------|
| C    | Convention | Coding standard violations|
| R    | Refactor   | Code that could be improved |
| W    | Warning    | Likely coding problems   |
| E    | Error      | Errors that prevent running the code |
| F    | Fatal      | Fatal errors that block analysis |

---

**Fixing the Example:**
```python
"""
This module demonstrates a simple greeting function.
"""

def greet(name: str) -> None:
    """Greets the user by name."""
    print(f"Hello, {name}")

greet("Alice")
```

---

**Re-running Pylint:**
```bash
pylint script.py
```

**New Output:**
```
--------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 7.50/10, +2.50)
```

---

**Commonly Used Pylint Options:**
1. **Run with a specific message category:**
   ```bash
   pylint --disable=C script.py  # Disable convention messages
   ```

2. **Generate a detailed report:**
   ```bash
   pylint --reports=y script.py
   ```

3. **Ignore specific errors:**
   ```bash
   pylint --disable=missing-docstring script.py
   ```

4. **Configure Pylint using a config file:**
   ```bash
   pylint --generate-rcfile > .pylintrc
   ```

---

**Why Use Pylint?**
- **Code Consistency:** Ensures adherence to PEP 8 standards.
- **Early Error Detection:** Finds logical errors before execution.
- **Improved Maintainability:** Helps keep the code clean and readable.

---
Running **`pylint --reports=y script.py`** generates a more detailed report with a summary of various metrics about your code. This includes statistics like the number of code lines, comments, classes, functions, and more.

---

**Example: script.py**
```python
"""
This module demonstrates a simple greeting function.
"""

def greet(name: str) -> None:
    """Greets the user by name."""
    print(f"Hello, {name}")

def add(a: int, b: int) -> int:
    """Adds two numbers."""
    return a + b

greet("Alice")
result = add(2, 3)
print(result)
```

---

**Running Pylint with Reports:**
```bash
pylint --reports=y script.py
```

---

**Sample Output:**
```
************* Module script
script.py:1:0: C0114: Missing module docstring (missing-module-docstring)

-------------------------------------------------------------------
Your code has been rated at 9.00/10 (previous run: 8.00/10, +1.00)

-------------------------------------------------------------------
Statistics by type
-------------------------------------------------------------------
+---------+-------+-----------+-----------+-----------+----------------+
|  Type   | Total |  Missed   |  Covered  |  % Good  |    Average     |
+---------+-------+-----------+-----------+-----------+----------------+
| Classes |   0   |     0     |     0     |   100%   |       0        |
| Methods |   0   |     0     |     0     |   100%   |       0        |
| Functions |  2   |     0     |     2     |   100%   |       2        |
| Statements|  6   |     0     |     6     |   100%   |       6        |
| Comments |   2   |     0     |     2     |   100%   |       2        |
| Docstrings|  2   |     0     |     2     |   100%   |       2        |
+---------+-------+-----------+-----------+-----------+----------------+

-------------------------------------------------------------------
Messages
-------------------------------------------------------------------
+----------------------------+------------+
| Message Type               | Occurrences|
+----------------------------+------------+
| convention (C)             |     1      |
| refactor (R)               |     0      |
| warning (W)                |     0      |
| error (E)                  |     0      |
| fatal (F)                  |     0      |
+----------------------------+------------+

-------------------------------------------------------------------
Global evaluation
-------------------------------------------------------------------
Your code has been rated at 9.00/10 (previous run: 8.00/10, +1.00)
```

---

**Report Breakdown:**
1. **Statistics by Type:**
   - **Classes:** Number of classes defined.
   - **Methods:** Number of methods in the classes.
   - **Functions:** Number of standalone functions.
   - **Statements:** Total executable lines of code.
   - **Comments:** Total number of comments.
   - **Docstrings:** Number of docstrings for functions/classes/modules.

2. **Messages Summary:**
   - **Convention (C):** Minor issues like missing docstrings or naming style violations.
   - **Refactor (R):** Code that can be improved for clarity or performance.
   - **Warning (W):** Potential problems or questionable code.
   - **Error (E):** Definite errors that would cause the program to fail.
   - **Fatal (F):** Serious issues that prevent Pylint from proceeding.

3. **Global Evaluation:**
   - Displays the overall score out of **10/10**, reflecting the code quality and adherence to best practices.

---

**Why Use `--reports=y`?**
- **Detailed Metrics:** Helps analyze code structure and maintainability.
- **Team Collaboration:** Useful for team code reviews and continuous integration (CI).
- **Historical Tracking:** Tracks improvements by comparing code quality scores.


# poetry

# 
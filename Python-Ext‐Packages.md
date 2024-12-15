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

# poetry

# 
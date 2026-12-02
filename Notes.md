# Python types intro
**Type Hints** are special syntax that allows declaring the type of a variable.

Without Type Hints:

```python
def get_full_name(first_name, last_name):
    full_name = first_name.title() +" "+ last_name.title()
    return full_name

print(get_full_name("john", "doe"))
```
Output:
```
John Doe
```
- The function takes input -> **first_name** and **last_name**.
- Converts the first letter of each one to upper case with **title()**.
- *Concatenates* them with a space in the middle.

With Type Hints:

Change:
```
(first_name, last_name)
```
to
```
(first_name : str, last_name : str)
```
Those are the Type hints.

```python
def get_full_name(first_name : str, last_name : str):
    full_name = first_name.title() +" "+ last_name.title()
    return full_name

print(get_full_name("john", "doe"))
```

Adding type hints normally doesn't change what happens from what would happen without them.
But now, imagine you are in the middle of creating that function, but with type hints.

At the same point, you try to trigger the autocomplete with Ctrl+Space and you see: list of supported functions.

Check this function, it already has type hints:

```python
def get_name_with_age(name: str, age: int):
    name_with_age = name + " is this old: " + age
    return name_with_age
```

Because the editor knows the types of the variables, you don't only get completion, you also get error checks.

Now you know that you have to fix it, convert age to a string with str(age):

```python
def get_name_with_age(name: str, age: int):
    name_with_age = name + " is this old: " + str(age)
    return name_with_age
```

## Simple Types
- int
- float
- bool
- byte
- str

```python
def get_items(item_a: str, item_b: int, item_c: float, item_d: bool, item_e: bytes):
    return item_a, item_b, item_c, item_d, item_e
```
# Naming Conventions:

## Variable Name:
Variable name must start with a letter or underscore. It contain letters, digits or underscores.

### Example:
* ‘my_variable’
* ‘count’
* ‘_value’
* ‘a1’
### Constants:
Constants are usually named with capital letters and underscores to make them stand out. They improve the readability and maintainability of code and represent fixed, unchanging values.

### Example:
* PI = 3.141
* MAX_VALUE = 100
* AUTHOR_NAME = “John Smith”
* DATABASE_URL = “[https://example.com/db”](https://example.com/db%E2%80%9D)

### Method Name:
For uniformity and clarity, use lowercase letters and underscores when naming methods, adhering to the PEP 8 style rule.

### Example:
*  def calculate_area (radius): return 3.14159 * radius * radius
*  def print_message (message): print (“Message:”, message)

### Package and Module Names:
Module names should adhere to the same rules, but without underscores, and package names should be written in lowercase.


### Class Name:
Python class names are written in CamelCase, which capitalises the first letter of each word.

### Example:
*  class PersonInfo: def_ init _(self, name, age): self.name = name self.age = age

## Exception Names:
Python exception names should have a clear ending of "Error" and be descriptive.
## Indentation:
Python indentation is essential for readability and code organisation. It adheres to the PEP 8 standard, which calls for four spaces for each level, and is used to create code blocks.

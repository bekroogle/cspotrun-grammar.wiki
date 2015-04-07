# C Spot Run (C.run) Language Reference

## Introduction

## Reference
### Variables
#### Types
C.run currently handles the following data types:
* `int` - for integer values (e.g. 1,2,-3)
* `real` - for floating point numbers (e.g. -3.14, .10, 1.0)
* `text` - for character strings (e.g. "See Spot Run")
* `list` - for heterogeneous arrays (e.g. [1, 3.14, "Spot", ["Nested", "List"]]) 

#### Declarations
Variables must be declared before they can be used. Declarations comprise a type followed by the variable identifier.

Examples:
```python
int i
real r
text t
list a
```

#### Assignment
Values can be assigned to variables during declaration (as an initialization) or after declaration, using an assignment statement. 

To initialize a variable during declaration just append the assignment operator and value to the end of a declaration:

```python
int i = 3
real r = 355 / 113
text t = "See Spot Run!"
list a = [i, 3.14159, t, "Go Spot!"]
```

### I/O
#### Output
Simple output is handled via the `print` statement. It's composed of the keyword `print` followed by a string expression.

Example:
```python
# Simple string:
# Output: See Spot catch the frisbee!
print "See Spot catch the frisbee!"

# Concatenated string expression:
# Output: See Spot play piano.
text activity = "play piano"
print "See Spot "+ activity + "."
```

#### Input
As C.run is a web-based language, input is handled through 'prompt' dialog pop-ups (like alerts, with an input field). Therefore, C.run input is handled through the `prompt` expression, which returns the user's input.

Example:
```python
# Using the prompt expression in an assignment:
# User input is coerced to an integer value to match variable type.
int i = prompt "Please enter a number:"
```
### Control Structures
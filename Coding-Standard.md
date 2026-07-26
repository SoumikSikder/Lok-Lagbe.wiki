# Coding Standard for React (JavaScript)
## Naming Conventions
### Prop Name:
Prop (properties) name should always use camelCase

Example: 

<img width="332" height="305" alt="image" src="https://github.com/user-attachments/assets/68cdd1e5-d84a-437e-bb4f-c958b227ee52" />

### Constant Name: 
Constants should be written in all uppercase letters with underscores separating words

Example:

<img width="437" height="123" alt="image" src="https://github.com/user-attachments/assets/71a9f39b-cc7e-40ac-95ac-86083929b65d" />

### Method Name: 
Prefix all non-React methods within a component with an underscore

Example: 

<img width="298" height="257" alt="image" src="https://github.com/user-attachments/assets/5c3be4a8-0a9a-4800-bc5e-bc32731b0dd9" />

### File and Component Name:
File name and component name must be identical, using PascalCase

Example:

<img width="401" height="258" alt="image" src="https://github.com/user-attachments/assets/e52eba61-c2bf-4aeb-8d4f-71214c34e7b0" />

### Class Name:
Class names should use the PascalCase naming convention

## Indentation

Each prop should be placed on its own indented line, with the closing bracket aligned to the opening tag rather than trailing the last prop

If props fit in one line then keep it on the same line

Use 4 spaces for indentation

Example:

<img width="532" height="324" alt="image" src="https://github.com/user-attachments/assets/2e39b934-83bf-4c8d-ab98-dac215dce20e" />

## Reference

Coding standard reference guide and code snippets taken from: https://github.com/pillarstudio/standards/blob/master/reactjs-guidelines.md


# Coding Standard for Django (Python)
## Naming Conventions
### Variable Name:
Use underscores, not camelCase, for variable, function, and method names

Example:

<img width="335" height="167" alt="image" src="https://github.com/user-attachments/assets/5ff90183-d014-471f-b21d-1301f0ec6bb9" />


Model field names should also be all lowercase, using underscores instead of camelCase

Example:

<img width="462" height="258" alt="image" src="https://github.com/user-attachments/assets/7b82b6ca-f9dd-4383-b291-59b46d15e393" />

### Constant Name:
For model fields that use choices, define each choice as a mapping with an all-uppercase name as a class attribute on the model

Example:

<img width="377" height="211" alt="image" src="https://github.com/user-attachments/assets/b8c33016-ca28-4525-8d5b-397a1c0a8b27" />

### Method Name:
Use underscores, not camelCase, for method names, following the same convention as variable names

Example:

<img width="277" height="103" alt="image" src="https://github.com/user-attachments/assets/ca87edcb-4d05-4b3a-83f6-042c44945614" />

The first parameter in a Django view function should always be called request, not req

### Class Name:
Use InitialCaps (PascalCase) for class names, or for factory functions that return classes

## Model Style
### Field Ordering:
Field names should be all lowercase, using underscores instead of camelCase

Example:

<img width="531" height="262" alt="image" src="https://github.com/user-attachments/assets/5a590540-2684-4b89-8be8-ac34e16ea864" />

### Meta Class Placement:
class Meta should appear after the fields are defined, with a single blank line separating the fields from the class definition

Example:

<img width="580" height="393" alt="image" src="https://github.com/user-attachments/assets/c18ae1a8-52aa-41c0-b453-20f2166501c5" />

## Indentation
Python files use 4 spaces per indentation level; HTML files use 2 spaces. Line length is limited to 88 characters in code, and 79 characters for documentation, comments, and docstrings

Example:

<img width="329" height="123" alt="image" src="https://github.com/user-attachments/assets/332f87e1-d485-4c8f-a28f-afb1f3e45300" />


## Reference
Coding standard reference guide and code snippets taken from: https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/













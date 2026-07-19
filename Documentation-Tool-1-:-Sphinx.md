# Overview
***


**Sphinx** is an open-source documentation generator primarily used for Python projects. It converts plain text written in reStructuredText (.rst) or Markdown into professional-looking documentation in formats such as HTML, PDF, and EPUB.

# Key Features
* Generates clean and professional documentation.
* Supports automatic documentation from Python source code.
* Produces multiple output formats (HTML, PDF, EPUB, etc.).

## Installation

Click [here](https://www.youtube.com/watch?v=J00rWrfn5OM&t=316s)

### or,

Follow these simple steps:
### Step 1: Create a documentation folder
mkdir docs

cd docs

### Step 2: Install Sphinx
pip install sphinx

### Step 3: Verify the installation
sphinx-build --version

### Step 4: Create a new Sphinx project
sphinx-quickstart

### Step 5: Build the documentation
make html


# Usage of Sphinx

Here are the source code those we have created for test sphinx documentation:

### addition.py
```python
   def add(a, b):
    """
    Adds two numbers.

    :parameter a: First number
    :parameter b: Second number
    :return: Sum of the two numbers
    """
    return a + b
```

### subtraction.py
```python
   def subtraction(a,b):
    """ 
    Subtracts the second number from the first.

    :parameter a: First number
    :parameter b: Second number
    :return: Difference of the two numbers
    """
    return a - b
```


### Here are the excellent documentation produced by sphinx :



<img width="799" height="217" alt="addition" src="https://github.com/user-attachments/assets/101f2896-3153-4760-b7e1-af8d5aebc13d" />
<img width="775" height="242" alt="subtraction" src="https://github.com/user-attachments/assets/df5cf5ad-78f3-480f-b98e-a70a3f2b522f" />



# Advantages of Sphinx

* Easy to use once it is set up.
* Generates multiple output formats, including HTML, PDF, EPUB, and LaTeX.
* Automatic documentation generation from Python docstrings using extensions like autodoc.


# Disadvantages of Sphinx

* Mastering the syntaxes and understanding the configuration options can take time for beginners.
* Specially build for python 



### Here you can know more about sphinx:

Click [sphinx](https://www.sphinx-doc.org/en/master/)














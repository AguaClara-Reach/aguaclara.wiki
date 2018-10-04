# Style and Documentation Guide

## Naming Conventions
When possible, follow [Python's Style Guide (PEP 8)](https://www.python.org/dev/peps/pep-0008/#naming-conventions). In particular:  
Global Variables within a file should be UPPER_CASE_WITH_UNDERSCORES.  
Other variables should be CapWords (AKA CamelCase).  
Classes should also be CamelCase.  
Functions should be lower_case_with_underscores.

## Formatting
Arrays should be ordered from smallest entry to largest entry.

## Units
Units should be in terms of meters, kilograms, seconds, Kelvin, and/or Watts.  
Plant flowrate is not an exception; the user will need to convert the units to cubic meters themselves if they do not attach pint units to it.

## Style
For an explanation of what style your Python code should be, see the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
Notes.

You do not have to pay particular attention to the sections on:
* Generators
* Lambda expression
* Deprecated
* Function/method decorators
* Threading
* Power features

Pay close attention to:
* Everything in the Python Style Rules section
* Pay **VERY** close attention to the section on naming

## Documentation
For a detailed explanation of how to document functions, see the [numpy documentation guide](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt).
Pay particular attention in the docstring section to:
* 1 - Short summary
* 3 - Extended summary
* 4 - Parameters
* NOTE: In addition to what is written here, be explicit about pre-conditions
  - For example, say we have function
```python
  def divide(x,y):
      return x/y
```
  We should include in our documentation that a precondition of y is that it      cannot be equal to 0.
* 5 - Returns
	* NOTE: In addition to what is written here, make sure you are being explicit about what your code is guaranteeing about its output.
* 8 - Raises








This page documents the pull request protocol and the process of code reviews.

## General Notes
* **Branch Development**: Use feature branches off of version release branches. Do **not** work on a branch directly off of master, or directly on the version release branch.
* **Commit Messages**: Make sure your commit messages fit the guidelines specified in the [Git]() section of this wiki.
* **What We’re Looking For**: When reviewing code, we are specifically looking at your code style, documentation, and test cases.

## Review Protocol
* Pull request feature branch against version release branch
* Include checklist of things that need to be accomplished, including test cases
* Make commits to that branch
* Each review should have only one part of the feature, each one must be approved before moving on to the next part
* Request reviews from:
    * two reviewers from [Fawn](https://github.com/orgs/AguaClara/people/fawnwong), [Aadil](https://github.com/orgs/AguaClara/people/prevosis), [Alyssa](https://github.com/orgs/AguaClara/people/avtrigg)
    * one additional member from the subteam or an otherwise relevant person
* Every review should include test cases (unless GUI or front end)
* When all items are completed and all changes are approved, the pull request can be merged

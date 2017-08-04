# Naming Conventions #  
When possible, follow [Python's Style Guide (PEP 8)](https://www.python.org/dev/peps/pep-0008/#naming-conventions). In particular:  
Global Variables within a file should be UPPER_CASE_WITH_UNDERSCORES.  
Other variables should be CapWords (AKA CamelCase).  
Classes should also be CamelCase.  
Functions should be lower_case_with_underscores.

# Formatting #  
Arrays should be ordered from smallest entry to largest entry.


# Units #  
Units should be in terms of meters, kilograms, seconds, Kelvin, and/or Watts.  
Plant flowrate is not an exception; the user will need to convert the units to cubic meters themselves if they do not attach pint units to it.

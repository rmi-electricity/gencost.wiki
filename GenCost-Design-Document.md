In which we describe good and useful things about the system we are building.

# Top-level discussion


# Modules
## 1. regressions
Input: a series of 2d matrices/dataframes

## 2. unit testing for regressions
#### _Bad input_
If the input is sufficiently bad (negative values, missing values, floats where there should be integers), the script should either return an error and return nothing; or it should return as many sensible output values as it can and return NULL values for the bad input rows and make a note of this in a log. @Alex; do we want the script to break completely or do the best that it can?
#### _Good input_
If the input values are within expected parameters, the output values should not be: 1. negative if only positive values are permitted; 2. highly unlikely (eg we find the central 99% of values for known dependent variables, and if our fitted value is outside of that range, then we may call it suspiciously unlikely); 3. missing; 4. all returned values should not be identical to each other
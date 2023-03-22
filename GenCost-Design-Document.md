In which we describe good and useful things about the system we are building.

# Top-level discussion
## Problems
### Dependent variable
The dependent variable is probably not, strictly-speaking, normally-distributed (eg it is count data, and likely cannot be negative; it is likely a gamma distribution)

### Independent variables
The independent variables that we are using in the current model are a manual composite of upstream variables, which we might want to reconsider at this point. We might consider implementing a regression model that does its own dimensionality reduction in order to avoid this issue.

## Regression options:

| Model | Dimensionality reduction | Can fit gamma distribution dependent variables | Is simple to implement | Notes |
--- | --- | --- | --- | --- |
|Generalized linear regression model|No|Yes|Yes|Not generally done in Python, but it seems that it's now [possible](https://scikit-learn.org/stable/modules/linear_model.html#generalized-linear-models). This is just a linear regression model that compensates for a non-normal dependent variable.|
|Generalized linear regression model|data2|data3|data4|data5|
|Generalized linear regression model|data2|data3|data4|data5|
|Generalized linear regression model|data2|data3|data4|data5|
|Generalized linear regression model|data2|data3|data4|data5|
|Generalized linear regression model|data2|data3|data4|data5|

# Modules
## 1. regressions

Input: a series of 2d matrices/dataframes
Output: 
- a series of 2d matrices/dataframes (ie the inputs) but with missing dependent values replaced by fitted values
- an error log

## 2. unit testing for regressions
@Alex- if the regression model breaks any of these rules, do we want to return fitted values and a log of errors/warnings, or do we want to just break the script and return no fitted values?


#### __Bad input__

If the input is sufficiently bad (negative values, missing values, floats where there should be integers), the script should either return an error and return nothing; or it should return as many sensible output values as it can and return NULL values for the bad input rows and make a note of this in a log.

#### __Good input__

If the input values are within expected parameters, the output values should not be: 1. negative if only positive values are permitted; 2. highly unlikely (eg we find the central 99% of values for known dependent variables, and if our fitted value is outside of that range, then we may call it suspiciously unlikely); 3. missing; 4. all returned values should not be identical to each other
RMI

Spring 2023

# Top-level discussion
## Problems
### Dependent variable
The dependent variable is probably not, strictly-speaking, normally-distributed (it is likely count data, and cannot be negative?; If so, it is likely a gamma distribution). If we do not fit a model that can compensate for this, then our beta values will be inaccurate, and some of our fitted values may be impossible (ie negative).

### Independent variables
The independent variables that we are using in the current model are a manual composite of upstream variables, which we might want to reconsider at this point. We might consider implementing a regression model that does its own dimensionality reduction in order to avoid this issue.

## Regression options:

| Model | Dimensionality reduction | Can fit gamma distribution dependent variables | Is simple to implement using out-of-the-box tools | Notes |
| --- | --- | --- | --- | --- |
|Linear regression model|No|No|Yes|This is what the legacy script uses.|
|Generalized linear regression model|No|Yes|Yes| Not generally done in Python, but it seems that it's now [possible](https://scikit-learn.org/stable/modules/linear_model.html#generalized-linear-models). This is just a linear regression model that compensates for a non-normal dependent variable.|
|Lasso linear regression model|Yes|No|Yes|This is a [model](https://en.wikipedia.org/wiki/Lasso_(statistics)) that goes through each predictor variable, and either keeps or omits them, based on their predictive power. It won't cluster our independent variables, nor will it do anything fancy in the modeling; it will just knock out uninformative independent variables.|
|Factor analysis + latent variable analysis|Yes|No|Only in R|[Factor analysis](https://en.wikipedia.org/wiki/Factor_analysis) is a tool for finding variables which correlate with each other, which are said to be manifest variables of the same 'latent' variable. [Latent variable analysis](https://en.wikipedia.org/wiki/Latent_variable_model) is a type of regression model that compensates for the ways in which these (many) manifest variables correlate with each other in predictable ways in order to predict another variable. For example, we might find, using FA, that shoe size, shirt size, and pant size all correlate with each other; we can call the latent variable that they all correlate with 'body size', and then use this insight to simplify 3 manifest variables into 1 latent variable which can be used in a regression model. This will give us more statistical insight into the ways in which our variables interact with each other, but TBD if we need that level of insight.|
|Scikit Learn univariate/multivariate imputation|No|No|Yes|If we give [Scikit Learn](https://scikit-learn.org/stable/modules/impute.html) a single variable, it will replace missing values with this variable's avg; if we give Scikit Learn a series of predictor variables (eg our whole mess of predictors), it will fit regression models on its own and use its findings to fill in the blank values. This is essentially an automated version of what we have going on now, and aside from how automatic it would be, it's hard to think of another virtue for this method.|


# Functions to be built
## 1. Regressions

Input: a series of 2d matrices/dataframes
Output: 
- a series of 2d matrices/dataframes (ie the inputs) but with missing dependent values replaced by fitted values
- an error log

## 2. unit testing for regressions
@Alex- if the regression model breaks any of these rules, do we want to return fitted values and a log of errors/warnings, or do we want to just break the script and return no fitted values?


#### __Bad input__

If the input is sufficiently bad (negative values, missing values, floats where there should be integers), the script should either return an error and return nothing; or it should return as many sensible output values as it can and return NULL values for the bad input rows and make a note of this in a log.

_I think we should run type, bounds, and probably a few other checks on all the inputs. If there are violations, we want to report them and fail. We've used [`pandera`](https://github.com/unionai-oss/pandera) for things like this and it works pretty well. We will likely just drop the bad data but I would rather do that explicitly rather than have it as part of the estimating process._ 

#### __Good input__

If the input values are within expected parameters, the output values should not be: 1. negative if only positive values are permitted; 2. highly unlikely (eg we find the central 99% of values for known dependent variables, and if our fitted value is outside of that range, then we may call it suspiciously unlikely); 3. missing; 4. all returned values should not be identical to each other
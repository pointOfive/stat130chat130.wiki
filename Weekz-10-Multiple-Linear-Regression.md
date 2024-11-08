# ~~Normal Distributions~~ Regression gettin' jiggy wit it

**LEC 1 New Topics**

1. [Correlation Association (IS NOT Causation)](Weekz-10-Multiple-Linear-Regression#)
    1. [DO NOT USE Correlation to Measure ANYTHING EXCEPT "Straight Line" Linear Association]
    2. [Correlation is just for Y = mx + b]
2. [Simple Linear Regression is Just a Normal Distribution]
    1. [Terminology: predictor, outcome, intercept and slope coefficients, and error terms]

**TUT/HW Topics**

1. [_import statsmodels.formula.api as smf_]
2. [_smf.ols_]
    1. ["R-style" formulas I]
    2. ["quoting" non-standard columns]
3. [_smf.ols("y~x", data=df).fit()_ and _.params_]
    1. [_.fittedvalues_]
    2. [_.rsquared_ "variation proportion explained"]
    3. [_.resid_ residuals and assumption diagnostics]
4. [_smf.ols("y~x", data=df).fit().summary()_ and _.tables[1]_ for Testing "On Average" Linear Association]

**LEC 2 New Topics / Extensions**

1. [Two(2) unpaired samples group comparisons]
2. [Two(2) unpaired sample permutation tests]
3. [Two(2) unpaired sample bootstrapping]
4. [Indicator variables and contrasts linear regression]

**Out of scope:**

1. Material covered in future weeks
2. Anything not substantively addressed above...
3. ...such as log odds in logistic regression...
4. ...such as...?


## LEC 1 New Topics

### Correlation Association (is Not Causation)

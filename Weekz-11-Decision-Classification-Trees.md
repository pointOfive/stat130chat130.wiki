# Machine Learning

**Tutorial/Homework: Topics**

1. [In sample versus out of sample](https://github.com/pointOfive/stat130chat130/wiki/Weekz-11-Multiple-Linear-Regression#multiple-linear-regression)
    1. [Interactions](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#interactions)
    2. [Categoricals](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#categoricals)
2. [Model Fitting](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#model-fitting)
    1. [Evidence-based Model Building](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#evidence-based-model-building)
    2. [Performance-based Model Building](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#performance-based-model-building)
    3. [Complexity, Multicollinearity, and Generalizability](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#complexity-multicollinearity-and-generalizability)

**Tutorial/Homework/Lecture Extensions**

These are topics introduced in the lecture that build upon the tutorial/homework topics discussed above

1. [Logistic Regression](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#logistic-regression)
    1. [Categorical to Binary Cat2Bin Variables](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#categorical-to-binary-cat2bin-variables)
1. [And Beyond](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#and-beyond)

**Lecture: New Topics**

1. I'm planning to just show you how I work on this kind of data with a pretty interesting example...

**Out of scope:**

1. Material covered in future weeks
2. Anything not substantively addressed above...
3. ...the deep mathematical details condition numbers, variance inflation factors, K-Folds Cross-Validation...
4. ...the actual deep details of log odds, link functions, generalized linear models...

## Tutorial/Homework: Topics

### Multiple Linear Regression

With $\epsilon_i \sim \mathcal{N}(0, \sigma)$ **simple linear regression** is 

$$Y_i = \beta_0 + \beta_1 x_i + \epsilon_i \quad \text{ or } \quad Y_i = \beta_0 + \beta_1 1_{[\textrm{``some group''}]}(k_i) + \epsilon_i$$


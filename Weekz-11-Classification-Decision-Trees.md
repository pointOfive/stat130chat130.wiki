# Machine Learning

**Tutorial/Homework: Topics**

1. [Classification Decision Trees](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#classification-decision-trees)
    1. [Classification versus Regression](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#classification-versus-regression) 
2. [`scikit-learn` versus `statsmodels`](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#scikit-learn-versus-statsmodels)
    1. [Feature Importances](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#feature-importances)
3. [Confusion Matrices](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#confusion-matrices)
    1. [Metrics](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#metrics)

4. [In Sample versus Out of Sample](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#in-sample-versus-out-of-sample)

**Tutorial/Homework/Lecture Extensions**

These are topics introduced in the lecture that build upon the tutorial/homework topics discussed above

1. [Model Fitting: Decision Trees Construction](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#model-fitting-decision-trees-construction) 
2. [Model Complexity and Machine Learning](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#model-complexity-and-machine-learning)
3. [Prediction](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#prediction)
    1. [ROC curves](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#roc-curves)
    2. [Partial Dependency Plots](https://github.com/pointOfive/stat130chat130/wiki/weekz-11-classification-decision-trees#partial-dependency-plots)

**Lecture: New Topics**

1. Let's see...


**Out of scope:**

1. Material covered in future weeks
2. Anything not substantively addressed above...
3. ...the deep mathematical details condition numbers, variance inflation factors, K-Folds Cross-Validation...
4. ...the actual deep details of log odds, link functions, generalized linear models...



## Tutorial/Homework: Topics


### Classification Decision Trees

**Decision Trees** predict the value of an **outcome** based on the sequential application of **rules** relative specific **predictor variables**.
In the first, "It's mine / I don't want it" example below, the first level of the **Tree** is a **predictor variable**, the second level is the **rule**, and the final level is the **outcome prediction**. This particular "cat example" **Decision Tree** intends to represent a humorous infinite loop so it's a bit ill-defined as far as **outcome predictions** and **predictor variables** are concerned, but it conveys the basic idea of a **Decision Tree**. A *more true* example of **Decision Tree** is provided after the first example. 

|![](https://i.pinimg.com/736x/59/5e/fe/595efe7ce27a4572c682846366d17a16.jpg)|
|-|
|![](https://images.datacamp.com/image/upload/v1677504957/decision_tree_for_heart_attack_prevention_2140bd762d.png)|

The **predictor variables** in the **Decision Tree** above are "Age", "Weight", and "Smoking" status.
And the **decision rules** are choices based on each of these, with the **decision rules** attached to "Weight" and "Smoking"
occurring *after* the **decision rules** associated with "Age" (and therefore representing an **interaction** in the same manner as previously encountered in **Multiple Linear Regression**).
While it may at first seem strange, it would be possible to repeatedly re-use the same **predictor variables** with different **decision rules** in the same **Decision Tree**. This can actually be quickly seen by the fact that, unlike the example above which has *three* possible outcomes for the **decision rule** associated "Age", *most* **Decision Tree** are actually so-called **Binary Decision Trees** which means each **node** has only a "left" and "right" **decision rule**. So if the "cancer risk" **Decision Tree** above were to be re-expressed as a **Binary Decision Trees** the first **decision rule** would only be `>30` or not which would point "left" to the same "Age" variable which would then split on `<18` where the `18-30` would point to the "right" to "Low Risk" and the "left" decision would then point to the currently existing **decision rule** for "Weight".


#### Classification versus Regression

The **outcomes** predicted by **Decision Trees** can be **numeric** or **categorical**. 

- **Multiple Linear Regression** is used to predict a **continuous outcome** whereas [Logistic Regression](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#logistic-regression) is used to predict a **binary categorical outcome**, and **linear models** for **general categorical outcomes** [are possible](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#and-beyond). 

- **Decision Trees** are most frequently deployed as **Classification Decision Trees** which are used to predict a **binary categorical outcome** but they may also be deployed as **Regression Decision Trees** which are used to predict a **continuous outcome**, and **Multi-Class Classification Decision Trees** for **general categorical outcomes** are an extremely natural extension of **Binary Classification Decision Trees**.

Prediction of **numeric outcomes** is referred to as **regression**.

- **Regression** may therefore be used as a more general term and need not specifically refer to the specific methodologies of **Simple** or **Multiple Linear Regression**, and indeed **regression** in general certainly does not refer to **Logistic Regression** which (perhaps confusingly) is a specific **classification** methodology.
- The (perhaps misnomered) titling of **Logistic Regression** is historical and references the similar **linear specification framework** that **Logistic Regression** shares with **Simple** and **Multiple Linear Regression**. 

Prediction of **categorical outcomes** is referred to as **classification**.

- **Classification** can refer to both **binary** or **multi-class classification**, but typically refers to the former while the latter is generally explicitly indicated when desired. 


### *scikit-learn* versus *statsmodels*

The `statsmodels` library provides **hypothesis testing** and **inference** for **Multiple Linear Regression**, **Logistic Regression**, and [other](https://www.statsmodels.org/stable/api.html) *statistical models*.  In contrast, `scikit-learn` (or synonymously `sklearn`) provides *NEITHER* statistical **hypothesis testing** *NOR* statistical **inference** despite providing [many **linear models**](https://scikit-learn.org/1.5/modules/linear_model.html), including **Multiple Linear Regression** and **Logistic Regression**.

This difference between `statsmodels` and `sklearn` may at first seem especially strange given the generally nearly analogous interfaces provided by both packages. Namely, both proceed on the basis of the same, "first specify, then fit, and finally use the model (for analysis or prediction)" deployment template. The reason for the contrasting distinction, then, is due to a deep differences between the perspectives of these two libraries. For you see while `statsmodels` is concerned with the (statistical **hypothesis testing** and **inference**) functionality of **statistical models**, `sklearn` instead approaches the problem from the perspective of **Machine Learning** which only concerns itself with the raw **predictive performance** capability of a model (and hence is unconcerned with statistical **hypothesis testing** and **inference**). 

```python
from sklearn import datasets
import pandas as pd
import statsmodels.formula.api as smf
from sklearn.linear_model import LinearRegression

cancer_data = datasets.load_breast_cancer()
cancer_df = pd.DataFrame(data=cancer_data.data, 
                         columns=cancer_data.feature_names)

MLR = smf.ols("Q('mean area') ~ Q('mean fractal dimension') + Q('smoothness error')", 
              data=cancer_df)
MLR_fit = MLR.fit()  # Fit the mulitple lienar regression model (MLR)
display(MLR_fit.summary())  # Hypothesis Testing and Inference

MLR2 = LinearRegression()
MLR2_fit = MLR2.fit(X=cancer_df[['mean fractal dimension','smoothness error']], 
                    y=cancer_df['mean area'])
print(MLR2.intercept_, MLR2.coef_)  # NEITHER Hypothesis Testing NOR Inference 
# Both estimated coefficients agree
# Both predictions agree
print(MLR_fit.predict(cancer_df[['mean fractal dimension','smoothness error']].iloc[:2,:]),
      MLR2_fit.predict(cancer_df[['mean fractal dimension','smoothness error']].iloc[:2,:]))
```


> The notion that raw **predictive performance** and statistical **inference** are "orthogonal" to each other (by which we mean they are distinct and independent of each other in some sense) was previously encountered in the example of **multicollinearity**. [As discussed in the previous chapter](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#complexity-multicollinearity-and-generalizability), high **multicollinearity** *reduces the ability of a model* to provide *precise* **statistical inference**, but it does not necessarily imply a degradation of a model's **predictive performance** (although excessively high **multicollinearity** can indeed eventually lead to catastrophic **model overfitting** if left completely unchecked).

But what then does the **Machine Learning** framework actually contribute over **statistical models** which are already "predictive models"? Well, by replacing the focus on **statistical inference** with a preoccupation on raw **predictive performance**, **Machine Learning** naturally sought to increase **model complexity** and sophistication. 

> But now as you may recall [from the same discussion from the previous chapter](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#complexity-multicollinearity-and-generalizability) surrounding **multicollinearity**, increased **model complexity** is precariously tied to model **overfitting**. So how can this precipitous and perilous risk be addressed? 

The answer provided by **Machine Learning** is to use *incredibly complex models* but to then **regularize** them. By "**regularize** them", which we call **regularization**, what we mean is that despite a model being *incredible complex*, we can still limit their expressibility by constraining a **model fit** in certain ways.  To get a sense of what such **regularization** might mean, in the case **Multiple Linear Regression** or **Logistic Regression** one form of **regularization** would be to enforce limitations on how big the *magnitudes* of *estimated* **coefficient parameters** are allowed to be. 

So what the **Machine Learning** framework provides beyond the **classical statistical inference paradigm** is the introduction of **model complexity tuning parameters** which extend **predictive models** in a manner that enables their **regularization**. This then actualizes the (now) "classic **Machine Learning** process" of **optimizing** (or **tuning**) the **predictive performance** of *incredibly complex models* through the process of **model complexity regularization tuning** (which is done as part of **model fitting** process). Therefore, while the `statsmodels` library is focussed on providing *statistical* **hypothesis testing** and **inference**, the  **Machine Learning** `sklearn` library is completely unconcerned with this. Instead, all the functionality of the `sklearn` library revolves around **regularization** strategies, the associated **model complexity parameters**, and their **tuning** for the purposes of RAW **predictive performance** alone. **Machine Learning** reimagines the objective of providing **statistical evidence** and **inference** into the objective of *just being AMAZINGLY GREAT at prediction*.  And fair enough. It's not a bad idea. But there are a few more considerations that we'll need to put in place before we'll really see the brilliance of this alternative **Machine Learning** perspective. 

> The code below gives an example of how **Machine Learning** works for a **Classification Decision Tree**.
> The "deeper" a **Classification Decision Tree** is the more *complex* and *sophisticated* predictions are.
> Indeed, every subsequent level in a **Classification Decision Tree** represents an additional **interaction**
> (of all the previous rules *AND* the new **decision rule** introduced with the new **Classification Decision Tree** depth level).
> But this is increased complexity is a double-edged sword because it can quickly become **overfit** to the data at hand,
> finding idiosyncratic associations in the dataset which do not actually generalize outside of the dataset. 
> The **Machine Learning** strategy here is the **regularize** the **Classification Decision Tree** to a **model complexity**
> (controlled by the **tree depth**) that appropriately finds **generalizable** associations without **overfitting**.

```python
from sklearn.tree import DecisionTreeClassifier, plot_tree
import matplotlib.pyplot as plt
import numpy as np

# Make Benign 0 and Malignant 1
# JUST RUN THIS ONCE!!
cancer_data.target = 1-cancer_data.target 
cancer_data.target_names = np.array(['Benign\n(negative)','Malignant\n(positive)'])

# Increase for more Model Complexity
Model_Complexity_Tuning_Parameter = 5 
# Decrease to for more Regularization

# Initialize and train the Decision Tree classifier
clf = DecisionTreeClassifier(max_depth=Model_Complexity_Tuning_Parameter, random_state=42)
clf.fit(X=cancer_df, y=cancer_data.target)
# The outcome has changed compared to the earlier multiple linear regression model...

plt.figure(figsize=(12, 4), dpi=200)
plot_tree(clf, feature_names=cancer_data.feature_names.tolist(), 
          class_names=cancer_data.target_names.tolist(), 
          filled=True, rounded=True)
plt.title("Decision Tree (Depth = "+str(Model_Complexity_Tuning_Parameter)+")")
plt.show()
```

#### Feature Importances

Unlike with **linear models** which have some interpretable mathematical expression which determines predictions,
predictions from **Decision Trees** require the traversal down a **tree** based on a number of **decision rules** 
made at each **node** of the **tree**. Another difference is that there are no **coefficient parameters** 
which indicate the nature of the relationship between the **outcome** and **predictor variables**. Instead, 
in a **Decision Trees** it's the **decision rules** encountered at each **node** in the traversal down a **tree**
which capture the nature of the relationship between the **outcome** and **predictor variables**. 

Interestingly, the way predictions are made in **Decision Trees** actually offers an additional opportunity to understand the relationship of the **outcome** and **predictor variables** in a manner that does not immediately come to mind when considering the **linear prediction form** of a **linear model**. Besides just "reading down the tree" to understand how the **outcome** is driven by **predictor variables**, since each **decision rule** in the **tree** "explains" (in some manner) some amount of the **outcomes** in the data, we can determine the proportion of the explanation of the **outcomes** in the data that should be attributable to each **predictor variables** (since each **decision rule** is attached to a single **predictor variable**). 

```python
import plotly.express as px

feature_importance_df = pd.DataFrame({
    'Feature': cancer_data.feature_names.tolist(),
    'Importance': clf.feature_importances_
}).sort_values(by='Importance', ascending=False).reset_index()

fig = px.bar(feature_importance_df[:15], y='Feature', x='Importance', 
             title='Feature Importance')
fig.show()

# #https://stackoverflow.com/questions/52771328/plotly-chart-not-showing-in-jupyter-notebook
# import plotly.offline as pyo
# # Set notebook mode to work in offline
# pyo.init_notebook_mode()
```

### Confusion Matrices

First, what does *just being AMAZINGLY GREAT at prediction* mean? 
Let's consider this question in the context of **classification**. 
Here, we're concerned with predicting a binary outcome, and it's customary to refer to an outcome of $1$ as a *positive*
and correspondingly, an outcome of $0$ as a *negative* (even if that's *not quite right*). 
A *positive* or *negative* prediction then can be *true* or *false*, which leads to the following possibilities,
the consideration of which is known as a **confusion matrix**.  


|                     | Predicted "Negative"      | Predicted "Positive"      |
|---------------------|---------------------------|---------------------------|
| Actually "Negative" | **True** *Negative* (TN)  | **False** *Positive* (FP) |
| Actually "Positive" | **False** *Negative* (FN) | **True** *Positive* (TP)  |


#### Metrics

There are a [great variety](https://en.wikipedia.org/wiki/Sensitivity_and_specificity) of so-called **metrics** by which the **confusion matrix** may be examined. The following are the "most common **metrics**" that students will initially come across. But certainly the many different **metrics** even beyond these each have their own particular use-cases and purposes depending on the specific contexts at play. 

1. **Accuracy** measures the proportion of true results (both true positives and true negatives) in the population.

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
    
2. **Sensitivity** measures the proportion of actual positives that are correctly identified.

$$\text{Sensitivity} = \frac{TP}{TP + FN}$$

3. **Specificity** measures the proportion of actual negatives that are correctly identified.

$$\text{Specificity} = \frac{TN}{TN + FP}$$

4. **Precision** measures the proportion of positive identifications that were actually correct.

$$\text{Precision} = \frac{TP}{TP + FP}$$


> You have already seen in the link above how many different **metrics** there are. 
> This is because of how many different applications are interested in **classification**
> and then results from the nature of the differences in the objectives and priorities of these different domains.
> It's worse than that though as there are many *synonyms* and highly related *terminologies*.  
> For example, **Sensitivity** is also called **Recall**, and there is something call the **ROC curve** which usually visualizes **Sensitivity** versus **Specificity**, but there is also the alternative **Recall-Precision** curve visualizes
which **Sensitivity** (i.e., **Recall**) versus **Specificity**.  And **Sensitivity** and **Recall** are also called the
> **True Positive Rate** whereas **Specificity** is called the **True Negative Rate**. 
> The **False Positive Rate** is 1-**True Negative Rate** (or 1- **Specificity**)
> and the **False Negative Rate** 1-**True Positive Rate** (or 1- **Sensitivity** or (or 1- **Recall**)).
> The **False Positive Rate** is also the same concept as **Type I** error $\alpha$ in **hypothesis testing**
> while the **False Negative Rate** is also the same concept as **Type II** error $\beta$ in **hypothesis testing**.
> Indeed, there are a lot of concepts, and a lot of terminology, and a lot of relationships and equivalences, 
> and it can indeed get very confusing very quickly if you let it!

### In Sample Versus Out of Sample

Obviously we'd prefer for most predictions made by a model to be **True** rather than **False** with respect to the **confusion matrix** of the previous section. But here we have a second question to ask. Namely, for what data do we *REALLY* care about the predictions being **True** rather than **False**? And the answer is: we really only care about predictions for *new data since we don't need predictions for the data we already have.* This consideration was [discussed previously last week](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#performance-based-model-building) and is concerned with the notion of "in sample" versus "out of sample" **model performance**. Respectively, this refers to *data used to fit the model* (which we'd expect the model to be able to predict fairly well since it's already "seen" this data) and *new data not used to fit the model* (which present a much more interesting prediction proposition for the model since "it's being asked make predictions for new data it hasn't seen before").  

The "in sample" versus "out of sample" consideration is also known as the **train-test** framework. In `sklearn` this functionality is available through `train_test_split` but it is also possible to just use the *pandas* `.sample(...)` method.

```python
from sklearn.model_selection import train_test_split
import numpy as np

np.random.seed(130)
training_indices = cancer_df.sample(frac=0.5, replace=False).index#.sort_values()
testing_indices = cancer_df.index[~cancer_df.index.isin(training_indices)]
print(training_indices)
print(testing_indices)

np.random.seed(130)
train,test = train_test_split(cancer_df, train_size=0.5)
print(train.index)  
print(test.index)
```

Try out the code below to determine what level of **model complexity** leads to the best **out of sample predictive performance**.

```python
import seaborn as sns
from sklearn.metrics import confusion_matrix

# Increase for more Model Complexity
Model_Complexity_Tuning_Parameter = 2 
# Decrease to for more Regularization

# Initialize and train the Decision Tree classifier
clf = DecisionTreeClassifier(max_depth=Model_Complexity_Tuning_Parameter, random_state=42)
clf.fit(X=cancer_df.iloc[training_indices, :], y=cancer_data.target[training_indices])
# The outcome has changed compared to the earlier multiple linear regression model...

plt.figure(figsize=(12, 4), dpi=200)
plot_tree(clf, feature_names=cancer_data.feature_names.tolist(), 
          class_names=cancer_data.target_names.tolist(), 
          filled=True, rounded=True)
plt.title("Decision Tree (Depth = "+str(Model_Complexity_Tuning_Parameter)+")")
plt.show()

# Predict on the test set
y_pred = clf.predict(cancer_df.iloc[testing_indices, :])

# Generate the confusion matrix
conf_matrix = confusion_matrix(cancer_data.target[testing_indices], y_pred)

# Get the target names for 'benign' and 'malignant'
target_names = cancer_data.target_names.tolist()

# Set up a confusion matrix with proper labels using target names
plt.figure(figsize=(6, 4))
sns.heatmap(conf_matrix, annot=True, fmt='d', cmap='Blues', 
            xticklabels=[f'Predicted {label}' for label in target_names], 
            yticklabels=[f'Actually {label}' for label in target_names])

plt.title('Confusion Matrix (Depth = '+str(Model_Complexity_Tuning_Parameter)+')')
plt.xlabel('Predicted Label')
plt.ylabel('True Label')

# Add custom labels for FP, FN, TP, and TN
plt.text(0.5, 0.1, "True Negative (TN)", fontsize=12, color='red', ha='center', va='center')
plt.text(1.5, 0.1, "False Positive (FP)", fontsize=12, color='red', ha='center', va='center')
plt.text(0.5, 1.1, "False Negative (FN)", fontsize=12, color='red', ha='center', va='center')
plt.text(1.5, 1.1, "True Positive (TP)", fontsize=12, color='red', ha='center', va='center')

plt.show()
```



## Tutorial/Homework/Lecture Extensions

### Model Fitting: Decision Trees Construction

The process of **model fitting** for a **Decision Tree** is the determination of which **rules** based on **predictor variables** best predict the **outcome variables** for a given dataset.

- This **model fitting** process actually just amounts to the "exhaustive" search of every possible **decision rule** that could be added to an existing **Decision Tree**, and then constructing the **Decision Tree** by adding the identified "optimal" **rule** to sequentially "grow" the **Decision Tree**. 
- The "sequentially optimal" nature of this **Decision Tree** construction process makes this **model fitting** process a so-called "greedy search algorithm", where the meaning of "optimality" must be defined according to some "arbitrary" criterion.
- In the case of **regression** the "arbitrary" criterion determining "optimality" is typically **mean squared error** (which is just an ever-so-slight reformulation of $R^2$) along with a so-called **complexity penalty** or **stopping rule** (which we shall discuss later).

$$R^2 = \frac{\sum_{i}(y_{i}-\hat y_{i})^{2}}{\sum_{i}(y_{i}-{\bar {y}})^{2}} \quad \quad MSE = \frac{\sum_{i}(y_{i}-\hat y_{i})^{2}}{n}$$

- In the case of **classification** the "arbitrary" criterion determining "optimality" is typically **Gini impurity** or **entropy** again along with with a so-called **complexity penalty** or **stopping rule** (which again we shall discuss later).


### Model Complexity and Machine Learning

The section up above *scikit-learn* versus *statsmodels*

Last week contrasted [Evidence-based Model Building](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#evidence-based-model-building) with [Performance-based Model Building](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#performance-based-model-building) and therefore arrived at an initial introduction to the topics of [Complexity, Multicollinearity, and Generalizability](https://github.com/pointOfive/stat130chat130/wiki/Weekz-10-Multiple-Linear-Regression#complexity-multicollinearity-and-generalizability). We'll now return to illustrating and considering these concepts through the specific example of **Classification Decision Trees**. This allows us to concretely examine the perspective of **Machine Learning** which views **predictive performance** through the lens of **Model Complexity**. 
 


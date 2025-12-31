# 📖 What are Learning Curves? 

<div align="center">

**Understanding the Most Powerful Diagnostic Tool in Machine Learning**

![Learning Curves Diagram](https://raw.githubusercontent.com/willow788/Experimenting-with-Learning-Curves/main/Demonstation/LearningCurves.png)

</div>

---

## 🎯 Definition

> **Learning Curve**: A plot that shows how a machine learning model's performance changes as the size of the training dataset increases.

Learning curves typically show:
- 📈 **Training Score**: Performance on the training data
- 📉 **Validation Score**: Performance on unseen validation data
- 📊 **X-axis**: Training set size
- 📊 **Y-axis**: Performance metric (accuracy, R², etc.)

---

## 🤔 Why Are They Important?

Learning curves answer critical questions: 

| Question | Learning Curve Answer |
|----------|----------------------|
| **Is my model overfitting?** | Large gap between training and validation curves |
| **Is my model underfitting?** | Both curves low and flat |
| **Will more data help?** | Validation curve still improving as data increases |
| **Is my model ready?** | Curves converge at acceptable performance |
| **Which model is better?** | Compare curves of different models |

---

## 📊 Anatomy of a Learning Curve

```
Performance
    ↑
1. 0 │                    ┌──── Training Score
    │                 ┌──┘
0.8 │              ┌──┘
    │           ┌──┘        ┌──── Validation Score
0.6 │        ┌──┘        ┌──┘
    │     ┌──┘        ┌──┘
0.4 │  ┌──┘        ┌──┘
    │  │        ┌──┘
0.2 │  │     ┌──┘
    │  │  ┌──┘
0.0 └──┴──┴────────────────────────────→
    100  500  1000  5000  10000    Training Size
```

### Key Components:

1. **🔵 Training Score (Blue Line)**
   - Performance on data the model has seen
   - Usually starts high with small datasets
   - Typically decreases as more data is added

2. **🔴 Validation Score (Red Line)**
   - Performance on unseen data
   - Usually starts low with small datasets
   - Typically increases as more data is added

3. **📏 The Gap**
   - Distance between the two curves
   - Indicates generalization ability
   - Smaller gap = better generalization

---

## 🔍 Common Patterns and Interpretations

### 1️⃣ **High Variance (Overfitting)**

```
Score
  ↑
  │ Training ─────────────────
  │
  │
  │ Validation ───────┐
  │                   └─── Large Gap! 
  └─────────────────────────→ Size
```

**Characteristics:**
- ✅ High training score
- ❌ Low validation score
- 📏 Large gap between curves

**What it means:**
- Model memorizes training data
- Poor generalization to new data

**Solutions:**
- 🔧 Reduce model complexity
- 🔧 Add regularization (L1, L2)
- 🔧 Get more training data
- 🔧 Use dropout (neural networks)
- 🔧 Reduce features

---

### 2️⃣ **High Bias (Underfitting)**

```
Score
  ↑
  │
  │ Training ─────────────
  │ Validation ────────────
  │                Small Gap, Both Low! 
  │
  └─────────────────────────→ Size
```

**Characteristics:**
- ❌ Low training score
- ❌ Low validation score
- 📏 Small gap, but both curves low

**What it means:**
- Model too simple
- Can't capture data patterns

**Solutions:**
- 🔧 Increase model complexity
- 🔧 Add more features
- 🔧 Remove regularization
- 🔧 Train longer
- 🔧 Use more sophisticated model

---

### 3️⃣ **Good Fit (Just Right)** ✨

```
Score
  ↑
  │ Training ────────────┐
  │ Validation ──────────┤ Converging! 
  │                      └─ Small Gap, High Score
  │
  └─────────────────────────→ Size
```

**Characteristics:**
- ✅ High training score
- ✅ High validation score
- ✅ Small gap between curves

**What it means:**
- Model generalizes well
- Ready for deployment! 

**Next steps:**
- 🎯 Deploy the model
- 🎯 Monitor performance
- 🎯 Consider ensemble methods for marginal gains

---

### 4️⃣ **More Data Needed**

```
Score
  ↑
  │
  │ Training ──┐
  │           └── Both Still Improving
  │ Validation ──┐
  │             └─── Not Plateaued Yet
  └─────────────────────────→ Size
                            (Need more →)
```

**Characteristics:**
- 📈 Validation score still increasing
- 📈 Curves haven't plateaued
- 📏 Gap still present but decreasing

**What it means:**
- Model will benefit from more data
- Performance not maxed out yet

**Solutions:**
- 🔧 Collect more training data
- 🔧 Data augmentation
- 🔧 Synthetic data generation

---

## 🧮 Mathematical Foundation

### The Learning Curve Function

For a model `M`, training size `n`, the learning curve is:

```
LC(n) = { E_train(n), E_val(n) }
```

Where:
- `E_train(n)` = Training error with n samples
- `E_val(n)` = Validation error with n samples

### Expected Behavior

As `n → ∞`:
- Training error increases:  `E_train(n) ↗`
- Validation error decreases:  `E_val(n) ↘`
- Gap narrows: `|E_train(n) - E_val(n)| ↘`

---

## 💻 Implementation in Scikit-Learn

```python
from sklearn.model_selection import learning_curve
import numpy as np
import matplotlib.pyplot as plt

def plot_learning_curve(estimator, X, y, cv=5):
    """
    Generate a learning curve plot
    
    Parameters:
    -----------
    estimator : sklearn estimator
    X : features
    y : target
    cv : cross-validation folds
    """
    train_sizes, train_scores, val_scores = learning_curve(
        estimator, X, y,
        cv=cv,
        n_jobs=-1,
        train_sizes=np.linspace(0.1, 1.0, 10),
        scoring='r2',
        shuffle=True,
        random_state=42
    )
    
    # Calculate statistics
    train_mean = np. mean(train_scores, axis=1)
    train_std = np.std(train_scores, axis=1)
    val_mean = np.mean(val_scores, axis=1)
    val_std = np.std(val_scores, axis=1)
    
    # Create plot
    plt.figure(figsize=(10, 6))
    
    # Plot training scores
    plt.plot(train_sizes, train_mean, 'o-', color='blue',
             label='Training Score')
    plt.fill_between(train_sizes,
                     train_mean - train_std,
                     train_mean + train_std,
                     alpha=0.1, color='blue')
    
    # Plot validation scores
    plt.plot(train_sizes, val_mean, 's-', color='red',
             label='Validation Score')
    plt.fill_between(train_sizes,
                     val_mean - val_std,
                     val_mean + val_std,
                     alpha=0.1, color='red')
    
    # Formatting
    plt.xlabel('Training Set Size', fontsize=12)
    plt.ylabel('Score', fontsize=12)
    plt.title('Learning Curve', fontsize=14, fontweight='bold')
    plt.legend(loc='best')
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    
    return train_sizes, train_scores, val_scores
```

---

## 📚 Key Parameters

### `train_sizes`
```python
train_sizes=np.linspace(0.1, 1.0, 10)
```
- Controls how many data points to sample
- `np.linspace(0.1, 1.0, 10)` = 10 points from 10% to 100%

### `cv` (Cross-Validation)
```python
cv=5
```
- Number of folds for cross-validation
- Higher = more robust, but slower
- Typical values: 3, 5, 10

### `scoring`
```python
scoring='r2'  # For regression
scoring='accuracy'  # For classification
```
- Metric to evaluate model
- Choose based on your problem type

---

## 🎯 Practical Guidelines

### When to Use Learning Curves

✅ **DO use when:**
- Diagnosing model performance issues
- Deciding if you need more data
- Comparing different models
- Presenting model behavior to stakeholders

❌ **DON'T use when:**
- You only care about final performance
- Dataset is extremely large (use validation curves instead)
- Real-time predictions needed

### Best Practices

1. **Always use cross-validation** (`cv >= 3`)
2. **Plot with confidence intervals** (shaded regions)
3. **Use appropriate metrics** (R² for regression, accuracy/F1 for classification)
4. **Compare multiple models** on the same plot
5. **Save and document** your curves

---

## 📊 Real-World Example:  Housing Data

In our repository, we analyze housing prices: 

```python
# Model A: Simple Linear Regression
model_a = LinearRegression()

# Model B:  Polynomial Features
from sklearn.preprocessing import PolynomialFeatures
from sklearn.pipeline import Pipeline

model_b = Pipeline([
    ('poly', PolynomialFeatures(degree=2)),
    ('linear', LinearRegression())
])

# Compare both
for name, model in [('Model A', model_a), ('Model B', model_b)]:
    plot_learning_curve(model, X, y)
    plt.title(f'Learning Curve - {name}')
    plt.show()
```

See the results in: 
- ![Model A](https://raw.githubusercontent.com/willow788/Experimenting-with-Learning-Curves/main/Demonstation/modelA.png)
- ![Model B](https://raw.githubusercontent.com/willow788/Experimenting-with-Learning-Curves/main/Demonstation/ModelB.png)

---

## 🔗 Related Concepts

- **[Validation Curves](./Validation-Curves)** - How hyperparameters affect performance
- **[Overfitting & Underfitting](./Overfitting-and-Underfitting)** - Detailed diagnosis
- **[Cross-Validation](./Cross-Validation)** - Robust evaluation techniques
- **[Model Comparison](./Model-Comparison)** - Choosing the best model

---

## 📚 Further Reading

- [Scikit-learn Documentation](https://scikit-learn.org/stable/modules/learning_curve.html)
- [Andrew Ng's Machine Learning Course](https://www.coursera.org/learn/machine-learning) - Week 6
- [Python Machine Learning by Sebastian Raschka](https://sebastianraschka.com/books. html)

---

<div align="center">

**Now you understand learning curves! 🎓**

[🏠 Back to Home](./Home) | [⚡ Quick Start](./Quick-Start) | [🔬 Model Comparison](./Model-Comparison)

</div>
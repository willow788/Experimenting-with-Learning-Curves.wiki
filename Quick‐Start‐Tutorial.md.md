# ⚡ Quick Start Tutorial

<div align="center">

**Run Your First Learning Curve Analysis in 5 Minutes**

</div>

---

## 🎯 What You'll Accomplish

By the end of this tutorial, you will: 
- ✅ Load and explore the housing dataset
- ✅ Train a machine learning model
- ✅ Generate learning curves
- ✅ Interpret the results

**Time Required:** ~5 minutes  
**Difficulty:** Beginner

---

## 🚀 Step 1: Open the Notebook

1. Navigate to your project directory
2. Activate your virtual environment
3. Launch Jupyter: 

```bash
cd Experimenting-with-Learning-Curves
source venv/bin/activate  # On Windows: venv\Scripts\activate
jupyter notebook
```

4. Open: `Main Jupyter notebook code/housing.ipynb`

---

## 📊 Step 2: Understanding the Dataset

The housing dataset contains information about: 
- 🏠 **House features**: rooms, bedrooms, location
- 💰 **Median house value**: target variable
- 📍 **Geographic data**: latitude, longitude
- 👥 **Demographics**: population, households

### Quick Exploration

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split

# Load the data
housing = pd.read_csv('path/to/housing.csv')

# Quick overview
print(housing.info())
print(housing.describe())
print(housing.head())
```

---

## 🤖 Step 3: Train Your First Model

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# Prepare the data
X = housing.drop('median_house_value', axis=1)
y = housing['median_house_value']

# Handle categorical variables
X = pd.get_dummies(X, drop_first=True)

# Fill missing values
X = X.fillna(X.mean())

# Split the data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Scale features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train the model
model = LinearRegression()
model.fit(X_train_scaled, y_train)

# Evaluate
train_score = model.score(X_train_scaled, y_train)
test_score = model. score(X_test_scaled, y_test)

print(f"Training Score: {train_score:.4f}")
print(f"Test Score: {test_score:.4f}")
```

---

## 📈 Step 4: Generate Learning Curves

```python
from sklearn.model_selection import learning_curve
import matplotlib.pyplot as plt

def plot_learning_curve(estimator, X, y, title="Learning Curve"):
    """
    Generate and plot learning curves
    """
    train_sizes, train_scores, val_scores = learning_curve(
        estimator, X, y, 
        cv=5,
        n_jobs=-1,
        train_sizes=np.linspace(0.1, 1.0, 10),
        scoring='r2'
    )
    
    # Calculate mean and std
    train_mean = np.mean(train_scores, axis=1)
    train_std = np.std(train_scores, axis=1)
    val_mean = np.mean(val_scores, axis=1)
    val_std = np.std(val_scores, axis=1)
    
    # Plot
    plt.figure(figsize=(10, 6))
    plt.plot(train_sizes, train_mean, label='Training Score', 
             color='blue', marker='o')
    plt.fill_between(train_sizes, 
                     train_mean - train_std,
                     train_mean + train_std, 
                     alpha=0.15, color='blue')
    
    plt.plot(train_sizes, val_mean, label='Validation Score', 
             color='red', marker='s')
    plt.fill_between(train_sizes, 
                     val_mean - val_std,
                     val_mean + val_std, 
                     alpha=0.15, color='red')
    
    plt.xlabel('Training Set Size', fontsize=12)
    plt.ylabel('Score (R²)', fontsize=12)
    plt.title(title, fontsize=14, fontweight='bold')
    plt.legend(loc='best')
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.show()

# Generate the curve
plot_learning_curve(model, X_train_scaled, y_train, 
                   title="Housing Price Prediction - Learning Curve")
```

---

## 🔍 Step 5: Interpret the Results

### 📊 What to Look For:

| Pattern | Meaning | Action |
|---------|---------|--------|
| **Gap between curves** | Overfitting | Reduce complexity, add regularization |
| **Both curves low** | Underfitting | Increase complexity, add features |
| **Curves converging high** | Good fit | Model is performing well |
| **Curves still improving** | More data needed | Collect additional data |

### Example Interpretations:

```
┌─────────────────────────────────────────┐
│  High Training, Low Validation          │
│  → Overfitting                          │
│  → Try:  regularization, simpler model   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Both Low and Flat                      │
│  → Underfitting                         │
│  → Try: more features, complex model    │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Curves Meet at High Value              │
│  → Good Fit!  ✨                         │
│  → Model is ready                       │
└─────────────────────────────────────────┘
```

---

## 🎨 Step 6: Compare Multiple Models

```python
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import RandomForestRegressor

models = {
    'Linear Regression': LinearRegression(),
    'Decision Tree': DecisionTreeRegressor(random_state=42),
    'Random Forest': RandomForestRegressor(random_state=42, n_estimators=100)
}

# Plot learning curves for all models
fig, axes = plt.subplots(1, 3, figsize=(18, 5))

for idx, (name, model) in enumerate(models.items()):
    train_sizes, train_scores, val_scores = learning_curve(
        model, X_train_scaled, y_train,
        cv=5, n_jobs=-1,
        train_sizes=np.linspace(0.1, 1.0, 10)
    )
    
    train_mean = np.mean(train_scores, axis=1)
    val_mean = np.mean(val_scores, axis=1)
    
    axes[idx].plot(train_sizes, train_mean, label='Train', marker='o')
    axes[idx].plot(train_sizes, val_mean, label='Validation', marker='s')
    axes[idx].set_title(name, fontsize=12, fontweight='bold')
    axes[idx].set_xlabel('Training Size')
    axes[idx].set_ylabel('Score')
    axes[idx].legend()
    axes[idx].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

---

## 🎯 Quick Wins Checklist

After completing this tutorial: 

- [ ] Successfully loaded the housing dataset
- [ ] Trained a Linear Regression model
- [ ] Generated your first learning curve
- [ ] Interpreted the results
- [ ] Compared multiple models

---

## 🚀 Next Steps

Now that you've completed the basics: 

1. 📚 **Deep Dive**: Read [What are Learning Curves?](./What-are-Learning-Curves)
2. 🔬 **Explore Models**: Check [Model A vs Model B](./Model-Comparison)
3. 🎨 **Better Plots**: Learn [Visualization Techniques](./Visualization-Guide)
4. 🛠️ **Optimize**: Try [Hyperparameter Tuning](./Hyperparameter-Tuning)

---

## 💡 Pro Tips

> **Tip 1**: Always use cross-validation when generating learning curves for more robust results. 

> **Tip 2**:  Start with simple models (Linear Regression) before moving to complex ones (Random Forest).

> **Tip 3**: Save your plots!  They're great for presentations and reports.

```python
# Save your plot
plt.savefig('my_learning_curve.png', dpi=300, bbox_inches='tight')
```

---

## 🐛 Common Issues

### Import Error
```python
# If you get import errors, ensure all packages are installed
! pip install scikit-learn matplotlib pandas numpy
```

### Memory Issues
```python
# Use smaller train_sizes if you have memory constraints
train_sizes=np.linspace(0.1, 1.0, 5)  # Fewer points
```

### Slow Execution
```python
# Reduce cross-validation folds or use fewer jobs
cv=3  # Instead of 5
n_jobs=1  # Instead of -1
```

---

<div align="center">

**Congratulations! 🎉**

**You've completed your first learning curve analysis!**

[🏠 Back to Home](./Home) | [📚 Learn More](./What-are-Learning-Curves) | [🔬 Advanced Topics](./Model-Comparison)

</div>
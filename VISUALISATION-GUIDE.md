# 🎨 Visualization Guide

<div align="center">

**Create Beautiful, Publication-Ready Learning Curve Plots**

</div>

---

## 🎯 Why Visualization Matters

> "A picture is worth a thousand data points."

Good visualizations: 
- ✅ Communicate insights instantly
- ✅ Reveal patterns humans might miss
- ✅ Make presentations compelling
- ✅ Aid in debugging model issues
- ✅ Support data-driven decisions

---

## 📊 Basic Learning Curve Plot

### Minimal Example

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import learning_curve
from sklearn.linear_model import LinearRegression

# Generate learning curve data
train_sizes, train_scores, val_scores = learning_curve(
    LinearRegression(), X, y,
    train_sizes=np.linspace(0.1, 1.0, 10),
    cv=5
)

# Calculate means
train_mean = np.mean(train_scores, axis=1)
val_mean = np.mean(val_scores, axis=1)

# Plot
plt.figure(figsize=(10, 6))
plt.plot(train_sizes, train_mean, label='Training')
plt.plot(train_sizes, val_mean, label='Validation')
plt.xlabel('Training Size')
plt.ylabel('Score')
plt.legend()
plt.title('Learning Curve')
plt.grid(True)
plt.show()
```

---

## ✨ Professional Styling

### Enhanced Version with Confidence Intervals

```python
def plot_learning_curve_pro(estimator, X, y, title="Learning Curve"):
    """
    Create a professional learning curve with confidence intervals
    """
    # Generate data
    train_sizes, train_scores, val_scores = learning_curve(
        estimator, X, y,
        cv=5,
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
    
    # Create figure
    plt.figure(figsize=(12, 7))
    
    # Plot training scores
    plt.plot(train_sizes, train_mean, 'o-', color='#2E86AB', 
             label='Training Score', linewidth=2. 5, markersize=8)
    plt.fill_between(train_sizes, 
                     train_mean - train_std,
                     train_mean + train_std,
                     alpha=0.15, color='#2E86AB')
    
    # Plot validation scores
    plt.plot(train_sizes, val_mean, 's-', color='#A23B72',
             label='Validation Score', linewidth=2.5, markersize=8)
    plt.fill_between(train_sizes,
                     val_mean - val_std,
                     val_mean + val_std,
                     alpha=0.15, color='#A23B72')
    
    # Styling
    plt.xlabel('Training Set Size', fontsize=14, fontweight='bold')
    plt.ylabel('R² Score', fontsize=14, fontweight='bold')
    plt.title(title, fontsize=16, fontweight='bold', pad=20)
    plt.legend(loc='best', fontsize=12, frameon=True, shadow=True)
    plt.grid(True, alpha=0.3, linestyle='--')
    plt.tight_layout()
    
    # Add annotations
    final_train = train_mean[-1]
    final_val = val_mean[-1]
    gap = final_train - final_val
    
    plt.text(train_sizes[-1], final_train, f'  {final_train:.3f}',
             va='center', fontsize=10, color='#2E86AB', fontweight='bold')
    plt.text(train_sizes[-1], final_val, f'  {final_val:.3f}',
             va='center', fontsize=10, color='#A23B72', fontweight='bold')
    
    return plt.gcf()
```

---

## 🎨 Color Schemes

### Professional Color Palettes

```python
# Scientific
COLORS_SCIENTIFIC = {
    'train': '#1f77b4',  # Blue
    'val': '#ff7f0e',    # Orange
    'bg': '#f0f0f0'
}

# Corporate
COLORS_CORPORATE = {
    'train': '#003f5c',  # Dark Blue
    'val': '#ffa600',    # Gold
    'bg': '#ffffff'
}

# Colorblind-Friendly
COLORS_ACCESSIBLE = {
    'train': '#0173B2',  # Blue
    'val': '#DE8F05',    # Orange
    'bg': '#FFFFFF'
}

# Dark Theme
COLORS_DARK = {
    'train': '#00D9FF',  # Cyan
    'val': '#FF6B9D',    # Pink
    'bg': '#1e1e1e'
}

# Usage
def plot_with_theme(theme='scientific'):
    colors = {
        'scientific': COLORS_SCIENTIFIC,
        'corporate': COLORS_CORPORATE,
        'accessible':  COLORS_ACCESSIBLE,
        'dark': COLORS_DARK
    }[theme]
    
    plt. style.use('default')
    plt.rcParams['figure.facecolor'] = colors['bg']
    plt.rcParams['axes.facecolor'] = colors['bg']
    
    # Your plotting code here
    plt.plot(train_sizes, train_mean, color=colors['train'], label='Train')
    plt.plot(train_sizes, val_mean, color=colors['val'], label='Validation')
```

---

## 📊 Multiple Models Comparison

### Side-by-Side Subplots

```python
def compare_models(models_dict, X, y):
    """
    Compare multiple models with subplots
    
    Parameters:
    -----------
    models_dict : dict
        Dictionary of {'Model Name': estimator}
    """
    n_models = len(models_dict)
    fig, axes = plt.subplots(1, n_models, figsize=(6*n_models, 5))
    
    if n_models == 1:
        axes = [axes]
    
    for idx, (name, model) in enumerate(models_dict.items()):
        train_sizes, train_scores, val_scores = learning_curve(
            model, X, y, cv=5,
            train_sizes=np.linspace(0.1, 1.0, 10)
        )
        
        train_mean = np.mean(train_scores, axis=1)
        val_mean = np.mean(val_scores, axis=1)
        
        axes[idx].plot(train_sizes, train_mean, 'o-', label='Train', linewidth=2)
        axes[idx].plot(train_sizes, val_mean, 's-', label='Val', linewidth=2)
        axes[idx].set_title(name, fontsize=13, fontweight='bold')
        axes[idx].set_xlabel('Training Size')
        axes[idx].set_ylabel('Score')
        axes[idx].legend()
        axes[idx].grid(True, alpha=0.3)
    
    plt.tight_layout()
    return fig

# Usage
models = {
    'Linear Regression': LinearRegression(),
    'Ridge (α=1)': Ridge(alpha=1.0),
    'Lasso (α=0.1)': Lasso(alpha=0.1)
}

compare_models(models, X, y)
plt.savefig('model_comparison.png', dpi=300, bbox_inches='tight')
```

### Overlay Plot

```python
def plot_overlay_comparison(models_dict, X, y):
    """
    Overlay multiple model curves on single plot
    """
    plt.figure(figsize=(12, 7))
    
    colors = plt.cm.tab10(np.linspace(0, 1, len(models_dict)))
    
    for (name, model), color in zip(models_dict.items(), colors):
        train_sizes, train_scores, val_scores = learning_curve(
            model, X, y, cv=5,
            train_sizes=np.linspace(0.1, 1.0, 10)
        )
        
        val_mean = np.mean(val_scores, axis=1)
        
        plt.plot(train_sizes, val_mean, 'o-', 
                label=name, color=color, linewidth=2.5, markersize=7)
    
    plt.xlabel('Training Size', fontsize=14, fontweight='bold')
    plt.ylabel('Validation Score', fontsize=14, fontweight='bold')
    plt.title('Model Comparison - Validation Scores', 
             fontsize=16, fontweight='bold')
    plt.legend(loc='best', fontsize=11)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    
    return plt.gcf()
```

---

## 🎯 Interactive Visualizations

### Using Plotly

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots

def plot_interactive_learning_curve(estimator, X, y, title="Learning Curve"):
    """
    Create interactive learning curve with Plotly
    """
    train_sizes, train_scores, val_scores = learning_curve(
        estimator, X, y, cv=5,
        train_sizes=np.linspace(0.1, 1.0, 10)
    )
    
    train_mean = np.mean(train_scores, axis=1)
    train_std = np.std(train_scores, axis=1)
    val_mean = np.mean(val_scores, axis=1)
    val_std = np.std(val_scores, axis=1)
    
    fig = go.Figure()
    
    # Training score
    fig.add_trace(go.Scatter(
        x=train_sizes, y=train_mean,
        mode='lines+markers',
        name='Training Score',
        line=dict(color='#2E86AB', width=3),
        marker=dict(size=8)
    ))
    
    # Training confidence interval
    fig.add_trace(go.Scatter(
        x=np.concatenate([train_sizes, train_sizes[::-1]]),
        y=np.concatenate([train_mean + train_std, 
                         (train_mean - train_std)[::-1]]),
        fill='toself',
        fillcolor='rgba(46, 134, 171, 0.2)',
        line=dict(color='rgba(255,255,255,0)'),
        showlegend=False,
        hoverinfo='skip'
    ))
    
    # Validation score
    fig. add_trace(go.Scatter(
        x=train_sizes, y=val_mean,
        mode='lines+markers',
        name='Validation Score',
        line=dict(color='#A23B72', width=3),
        marker=dict(size=8, symbol='square')
    ))
    
    # Validation confidence interval
    fig.add_trace(go.Scatter(
        x=np.concatenate([train_sizes, train_sizes[::-1]]),
        y=np.concatenate([val_mean + val_std,
                         (val_mean - val_std)[::-1]]),
        fill='toself',
        fillcolor='rgba(162, 59, 114, 0.2)',
        line=dict(color='rgba(255,255,255,0)'),
        showlegend=False,
        hoverinfo='skip'
    ))
    
    fig.update_layout(
        title=dict(text=title, font=dict(size=18, family='Arial Black')),
        xaxis_title="Training Set Size",
        yaxis_title="Score",
        hovermode='x unified',
        template='plotly_white',
        height=600
    )
    
    return fig

# Usage
fig = plot_interactive_learning_curve(LinearRegression(), X, y)
fig.show()
# fig.write_html('learning_curve.html')
```

---

## 📈 Advanced Techniques

### 1. Logarithmic Scale

```python
# Useful when training sizes span multiple orders of magnitude
plt.semilogx(train_sizes, train_mean, label='Train')
plt.semilogx(train_sizes, val_mean, label='Validation')
```

### 2. Percentage Format

```python
# Show training size as percentage
train_sizes_pct = train_sizes / len(X) * 100

plt.plot(train_sizes_pct, train_mean)
plt.xlabel('Percentage of Training Data (%)')
plt.xlim([0, 100])
```

### 3. Time-Based Analysis

```python
import time

def plot_with_training_time(estimator, X, y):
    """
    Plot learning curve with training time overlay
    """
    train_sizes = np.linspace(0.1, 1.0, 10)
    train_times = []
    val_scores = []
    
    for size in train_sizes:
        n_samples = int(size * len(X))
        X_subset = X[:n_samples]
        y_subset = y[:n_samples]
        
        start = time.time()
        estimator.fit(X_subset, y_subset)
        train_times.append(time.time() - start)
        
        val_scores.append(estimator. score(X_test, y_test))
    
    fig, ax1 = plt.subplots(figsize=(10, 6))
    
    # Score
    color = 'tab:blue'
    ax1.set_xlabel('Training Set Size')
    ax1.set_ylabel('Validation Score', color=color)
    ax1.plot(train_sizes * len(X), val_scores, color=color, marker='o')
    ax1.tick_params(axis='y', labelcolor=color)
    
    # Training time
    ax2 = ax1.twinx()
    color = 'tab:red'
    ax2.set_ylabel('Training Time (s)', color=color)
    ax2.plot(train_sizes * len(X), train_times, color=color, marker='s')
    ax2.tick_params(axis='y', labelcolor=color)
    
    plt.title('Learning Curve with Training Time')
    fig.tight_layout()
    return fig
```
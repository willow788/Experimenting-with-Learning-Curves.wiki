# 🛠️ Installation Guide

<div align="center">

**Get Up and Running in Minutes**

</div>

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### System Requirements

| Requirement | Minimum Version | Recommended |
|-------------|----------------|-------------|
| **Python** | 3.11 | 3.11+ |
| **RAM** | 4 GB | 8 GB+ |
| **Disk Space** | 500 MB | 1 GB+ |

### Required Knowledge

- ✅ Basic Python programming
- ✅ Familiarity with Jupyter Notebooks
- ✅ Basic understanding of machine learning (helpful but not required)

---

## 🐍 Step 1: Install Python

### Windows
```bash
# Download from python.org or use winget
winget install Python. Python. 3.11
```

### macOS
```bash
# Using Homebrew
brew install python@3.11
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip
```

---

## 📦 Step 2: Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/willow788/Experimenting-with-Learning-Curves.git

# Or clone via SSH
git clone git@github. com:willow788/Experimenting-with-Learning-Curves.git

# Navigate to the directory
cd Experimenting-with-Learning-Curves
```

---

## 🌐 Step 3: Create a Virtual Environment

**Why use a virtual environment?**
- ✅ Isolate project dependencies
- ✅ Avoid version conflicts
- ✅ Keep your system Python clean

### Create and Activate

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your terminal prompt.

---

## 📚 Step 4: Install Dependencies

### Option A: Install Core Packages

```bash
pip install --upgrade pip
pip install jupyter numpy pandas matplotlib seaborn scikit-learn
```

### Option B: Create requirements.txt

Create a `requirements.txt` file:

```text name=requirements.txt
jupyter>=1.0.0
numpy>=1.24.0
pandas>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
ipykernel>=6.25.0
```

Install from file:
```bash
pip install -r requirements.txt
```

---

## 🔍 Step 5: Verify Installation

Run this verification script:

```python
# verify_installation.py
import sys

def check_package(package_name):
    try:
        __import__(package_name)
        print(f"✅ {package_name} installed successfully")
        return True
    except ImportError:
        print(f"❌ {package_name} NOT found")
        return False

packages = ['jupyter', 'numpy', 'pandas', 'matplotlib', 'seaborn', 'sklearn']
print(f"🐍 Python version: {sys.version}\n")
print("📦 Checking packages.. .\n")

all_good = all(check_package(pkg) for pkg in packages)

if all_good:
    print("\n🎉 All packages installed successfully!")
else:
    print("\n⚠️ Some packages are missing. Please install them.")
```

Run it:
```bash
python verify_installation.py
```

---

## 🚀 Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Your browser should open automatically.  Navigate to:
```
Main Jupyter notebook code/housing. ipynb
```

---

## 🎨 Optional: Install Additional Tools

### JupyterLab (Modern Interface)
```bash
pip install jupyterlab
jupyter lab
```

### Jupyter Notebook Extensions
```bash
pip install jupyter_contrib_nbextensions
jupyter contrib nbextension install --user
```

---

## 🐳 Alternative: Docker Installation

If you prefer Docker:

```dockerfile
# Dockerfile
FROM python: 3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . . 

EXPOSE 8888

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--allow-root", "--no-browser"]
```

Build and run:
```bash
docker build -t learning-curves . 
docker run -p 8888:8888 -v $(pwd):/app learning-curves
```

---

## ⚠️ Troubleshooting

### Issue:  `pip` command not found
**Solution:**
```bash
python -m pip install --upgrade pip
```

### Issue: Permission denied
**Solution:**
```bash
# Use --user flag
pip install --user jupyter numpy pandas matplotlib seaborn scikit-learn
```

### Issue: Jupyter kernel not found
**Solution:**
```bash
python -m ipykernel install --user --name=venv
```

### Issue: ModuleNotFoundError in Jupyter
**Solution:**
Make sure you're using the correct kernel.  In Jupyter: 
1. Click **Kernel** → **Change Kernel**
2. Select your virtual environment

---

## ✅ Installation Checklist

- [ ] Python 3.11+ installed
- [ ] Repository cloned
- [ ] Virtual environment created and activated
- [ ] All dependencies installed
- [ ] Installation verified
- [ ] Jupyter Notebook launches successfully
- [ ] Can open `housing.ipynb`

---

## 📞 Need Help?

- Check the [Troubleshooting](./Troubleshooting) page
- Visit the [FAQ](./FAQ)
- Open an issue on GitHub

---

## ⏭️ Next Steps

Once installation is complete: 
1. 📖 Read [Quick Start Tutorial](./Quick-Start)
2. 🏗️ Explore [Project Structure](./Project-Structure)
3. 🎓 Learn about [Learning Curves](./What-are-Learning-Curves)

---

<div align="center">

**Installation Complete! 🎉**

[🏠 Back to Home](./Home) | [➡️ Quick Start](./Quick-Start)

</div>
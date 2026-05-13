# Heart Failure Prediction

A data science project for predicting heart failure outcomes using machine learning techniques.

## Project Structure

```
Heart-Failure-Prediction/
├── venv/                      # Virtual environment (not pushed to GitHub)
├── .gitignore                 # Files to ignore in git
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Setup Instructions

### 1. Virtual Environment
A Python virtual environment has been created at `~/Heart-Failure-Prediction/venv/` to keep dependencies isolated from your system Python.

**Activate the virtual environment:**
```bash
cd ~/Heart-Failure-Prediction
source venv/bin/activate
```

You'll know it's activated when your terminal prompt shows `(venv)` at the beginning.

### 2. Installed Packages
The following packages have been pre-installed in your virtual environment:

- **jupyter** - Interactive notebooks for data exploration
- **pandas** - Data manipulation and analysis
- **scikit-learn** - Machine learning algorithms
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **numpy** - Numerical computing
- **scipy** - Scientific computing

### 3. GitHub Connection
Your project is now connected to GitHub!

**Repository:** https://github.com/manal-ahmed1/Heart-Failure-Prediction

**Push changes to GitHub:**
```bash
git add .
git commit -m "Your commit message"
git push
```

**Pull latest changes from GitHub:**
```bash
git pull
```

## What is a Virtual Environment?

A **virtual environment** is an isolated Python workspace that:
- ✅ Keeps project dependencies separate from your system Python
- ✅ Prevents version conflicts between projects
- ✅ Makes your project reproducible (others can use `requirements.txt`)
- ✅ Keeps your system clean

Think of it like a sandboxed container just for this project!

## Getting Started

1. **Activate the virtual environment:**
   ```bash
   source venv/bin/activate
   ```

2. **Create a Jupyter notebook:**
   ```bash
   jupyter notebook
   ```

3. **Start coding!**
   - Create notebooks in the root directory
   - Import packages like `import pandas as pd`, `from sklearn import models`

## Managing Dependencies

**To add a new package:**
```bash
pip install package-name
pip freeze > requirements.txt
git add requirements.txt
git commit -m "Add new dependency"
git push
```

**To install dependencies on another machine:**
```bash
source venv/bin/activate
pip install -r requirements.txt
```

## Git Workflow

1. **Make changes** to your files
2. **Stage changes:** `git add .`
3. **Commit:** `git commit -m "Descriptive message"`
4. **Push to GitHub:** `git push`

## Questions?

Refer to the [GitHub guide](https://guides.github.com/) for more information on Git workflows.

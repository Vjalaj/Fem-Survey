# Quick Start Guide

## ⚠️ IMPORTANT: Use Virtual Environment!

**Always use the virtual environment to avoid installing packages on your main machine!** The venv keeps all project packages isolated.

## Setup (First Time Only)

1. **Create a virtual environment** (one-time setup):
   ```powershell
   python -m venv venv
   ```

2. **Activate the virtual environment** (you'll see `(venv)` in your prompt):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. **Install dependencies** (only installs in venv, NOT on your machine):
   ```powershell
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**:
   ```powershell
   jupyter notebook
   ```

5. Open `insights.ipynb` in your browser and run all cells (Cell → Run All)

## Running the Notebook (After Initial Setup)

**ALWAYS activate venv first!** This ensures you're using the project's packages, not your machine's.

1. **Activate virtual environment** (check for `(venv)` in prompt):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

2. **Launch Jupyter**:
   ```powershell
   jupyter notebook
   ```

3. Open `insights.ipynb` and run cells as needed

## Using the Virtual Environment Kernel in VS Code

If using VS Code with Jupyter:

1. Open `insights.ipynb` in VS Code
2. Click the **kernel selector** in the top right corner
3. Select **"Python 3.x.x ('venv')"** - this is your virtual environment
4. ✅ Now the notebook will use packages from venv, not your system

**Why this matters:** Using the venv kernel ensures packages are isolated and won't interfere with other Python projects on your machine.

## Troubleshooting

### Execution Policy Error
If you get an execution policy error when activating the virtual environment:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Missing Packages
If you encounter missing package errors, **make sure venv is activated** first:
```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Wrong Kernel in Jupyter/VS Code
If cells fail with "ModuleNotFoundError":
- You're likely using the wrong Python kernel
- In VS Code: Click kernel selector → Choose Python from `venv` folder
- In Jupyter: Kernel → Change kernel → Select venv

### Check if venv is Activated
Your terminal prompt should show `(venv)` at the start:
```
(venv) PS C:\Darling\Code\Fem survey\Fem survey>
```
If you don't see `(venv)`, the virtual environment is NOT activated!

## Git Commands for GitHub

### Initialize Repository (First Time)
```powershell
git init
git add .
git commit -m "Initial commit: Gender Equality Survey Analysis"
```

### Connect to GitHub
```powershell
git remote add origin <your-github-repo-url>
git branch -M main
git push -u origin main
```

### Update Repository (After Changes)
```powershell
git add .
git commit -m "Your commit message"
git push
```

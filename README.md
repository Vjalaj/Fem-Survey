# Gender Equality Survey Analysis - India 2025

**GitHub Repository**: https://github.com/Vjalaj/Fem-Survey.git

A comprehensive data analysis project examining perceptions of gender equality, feminism, and related issues among males and females across urban and rural areas in India.

## 📊 Project Overview

**Survey Details:**
- **Sample Size**: 200 participants (100 males, 100 females)
- **Data Collection**: January 2025
- **Methodology**: Random sampling from various locations including college students

This project analyzes survey data collected from males and females across different locations (cities and villages) in India to understand:
- Current perceptions of gender equality in 2025
- Attitudes towards feminism and its role in society
- Differences in opinions between urban and rural populations
- Statistical relationships between demographic factors and opinions

## 📁 Project Structure

```
Fem survey/
│
├── insights.ipynb          # Main analysis notebook with visualizations
├── requirements.txt        # Python package dependencies
├── QUICKSTART.md          # Quick setup and usage guide
├── OBSERVATIONS.md        # Detailed survey observations and findings
├── README.md              # Project documentation (this file)
├── setup.bat              # Setup script for Windows
├── .gitignore             # Git ignore configuration
│
├── venv/                  # Virtual environment (not tracked by git)
│
└── data/
    ├── females.csv        # Survey responses from female participants
    └── males.csv          # Survey responses from male participants
```

## 📋 Survey Questions

Participants were asked 6 questions:

1. **Q1: Location** - Are you from a city or village?
2. **Q2: Current Equality** - Are males and females equal in current time as of January 2025?
3. **Q3: Role of Feminism** - What is the role of feminism in this?
4. **Q4: Feminism's Impact** - How is feminism affecting society today?
5. **Q5: Need for Equality** - Is there a need for equality?
6. **Q6: Definition of Equality** - What is your definition of equality?

Response scale: 
- `1` = Agree/Yes
- `0` = Neutral
- `-1` = Disagree/No

## 🔍 Analysis Features

The Jupyter notebook includes:
- **Descriptive Statistics**: Mean, variance, and standard deviation analysis
- **Data Visualization**: Bar charts, pie charts, and box plots
- **Comparative Analysis**: Gender-based and location-based comparisons
- **Statistical Testing**: 
  - Chi-square tests for independence
  - Cohen's d for effect sizes
  - Hypothesis testing
- **Insight Ratios**: Analysis of opinion consensus vs. division

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)
- Git (for cloning the repository)

### Installation

**⚠️ IMPORTANT**: Always use the virtual environment to avoid installing packages on your main machine!

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Vjalaj/Fem-Survey.git
   cd "Fem survey"
   ```

2. **Create a virtual environment** (isolates packages from your system):
   ```powershell
   python -m venv venv
   ```

3. **Activate the virtual environment** (MUST do this before installing anything):
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```
   
   If you encounter execution policy errors, run:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
   
   ✅ You'll see `(venv)` at the start of your terminal prompt when activated

4. **Install required packages** (only installs in venv, not your machine):
   ```powershell
   pip install -r requirements.txt
   ```

### Running the Analysis

**⚠️ ALWAYS activate the virtual environment first!**

1. **Activate virtual environment**:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

2. **Launch Jupyter Notebook** (will use venv packages):
   ```powershell
   jupyter notebook
   ```

3. **In VS Code**: Select the venv kernel
   - Open `insights.ipynb`
   - Click the kernel selector (top right)
   - Choose the Python interpreter from `venv` folder

4. **Run all cells** to execute the complete analysis (Cell → Run All)

## 📦 Dependencies

All packages are installed in the virtual environment (venv) to keep your system clean:

- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **numpy**: Numerical computing
- **scipy**: Scientific computing and statistical tests
- **statsmodels**: Advanced statistical modeling
- **jupyter**: Interactive notebook environment
- **ipython**: Enhanced interactive Python shell

## 📈 Key Findings

The analysis provides insights into:
- Gender differences in perceptions of equality
- Urban vs rural perspectives on feminism
- Statistical significance of demographic factors
- Areas of consensus and division in public opinion

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 📧 Contact

For questions or feedback, please open an issue in the GitHub repository.

## ⚠️ Important Disclaimer

This survey was conducted with a limited sample size (200 participants) using random sampling methods. The results **do not claim to represent society-wide trends or beliefs**. The sample size was too small and too random to draw definitive conclusions about Indian society as a whole.

For detailed observations and limitations, please see **[OBSERVATIONS.md](OBSERVATIONS.md)**.

## 🙏 Acknowledgments

This project required significant time and effort:
- Designing meaningful survey questions
- Collecting data from 200 participants (random individuals and college students)
- Data cleaning and preparation
- Comprehensive statistical analysis

**Thank you for your patience** in reviewing this analysis.

### 🤖 A Note on Tools & Resources

While I'd *love* to claim that I single-handedly derived all these statistical formulas from first principles while perched atop a mountain... that would be a lie. 😅

This project was made possible by:
- **Google** - My first stop for "how to do chi-square test in Python" (and the 47 Stack Overflow tabs that followed)
- **Data Analysis Books** - Recommended by IITG, which I definitely read cover-to-cover and didn't just skim for code examples (*cough*)
- **YouTube** - Where statistical concepts finally made sense after the 5th tutorial video
- **AI Assistants** - For debugging my code at 2 AM when I forgot a semicolon... wait, wrong language
- **Stack Overflow** - The real MVP for "pandas dataframe why u no work"

**Reality check**: Without these resources, this project would still be stuck at "Step 1: Install Python". Standing on the shoulders of giants (and helpful internet strangers) is how modern data science works, and I'm grateful for it! 🙏

---

**Note**: The data files contain survey responses with identifying information removed to protect participant privacy.

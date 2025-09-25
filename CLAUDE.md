# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Algorithmic Trading Course** (Curso de Trading Algorítmico Cuantitativo) built as an educational framework using Python and Jupyter notebooks. The project teaches quantitative trading through hands-on implementation of data analysis, strategy development, backtesting, risk management, and automated trading systems.

## Architecture

The project follows a **modular notebook-based architecture** where each component is implemented as a separate Jupyter notebook:

### Core Components (Sequential Workflow)
1. **NB00_Setup.ipynb** - Environment configuration and system verification
2. **NB01_Data_Connector.ipynb** - Data acquisition from financial APIs
3. **NB02_Strategy_Template.ipynb** - Trading strategy development framework
4. **NB03_Backtester.ipynb** - Historical strategy validation and performance metrics
5. **NB04_Risk_Manager.ipynb** - Position sizing and risk control systems
6. **NB05_Paper_Trading.ipynb** - Simulated trading implementation
7. **NB06_Live_Monitor.ipynb** - Real-time monitoring and alerts
8. **NB07_ML_Optimizer.ipynb** - Machine learning optimization (advanced)

### Directory Structure
```
├── notebooks/          # Main Jupyter notebooks (NB00-NB07)
├── notebooks-a/       # advance books 
├── documents/          # Course documentation and workbooks
├── config/            # Configuration files (risk profiles, settings)
├── data/              # Market data storage
│   ├── raw/          # Original downloaded data
│   ├── processed/    # Cleaned/processed data
│   └── signals/      # Generated trading signals
├── results/           # Analysis results
│   ├── backtests/    # Backtesting results
│   ├── paper/        # Paper trading results
│   └── live/         # Live trading results
├── logs/              # System logs
├── trading_env/       # Python virtual environment
├── features/          # Feature engineering outputs
├── models/            # Saved ML models
└── utils/             # Utility functions
```

## Environment Setup

### Virtual Environment
The project uses a Python virtual environment called `trading_env`:

**Activate environment:**
```bash
# macOS/Linux
source trading_env/bin/activate

# Windows
trading_env\Scripts\activate
```

**Deactivate when done:**
```bash
deactivate
```

### Key Dependencies
- **pandas, numpy** - Data manipulation and analysis
- **matplotlib, seaborn, plotly** - Data visualization
- **yfinance** - Financial data downloads
- **ta** (Technical Analysis Library) - Technical indicators
- **scikit-learn, lightgbm** - Machine learning
- **optuna** - Hyperparameter optimization
- **jupyter** - Interactive development environment

## Development Workflow

### Starting Development
1. **Always activate the virtual environment first**
2. **Start with NB00_Setup.ipynb** to verify system configuration
3. **Follow the sequential notebook order** (NB00 → NB01 → NB02 → etc.)
4. **Each notebook depends on the previous ones working correctly**

### Running Notebooks
```bash
# After activating trading_env
cd notebooks
jupyter notebook
```

### Configuration Management
- **Environment variables** stored in `.env` file (use `.env.template` as reference)
- **Risk management profiles** in `config/risk_config.json`
- **IG Markets API credentials** required for live data (stored in `.env`)

## Common Tasks

### Setup New Environment
```bash
python3 -m venv trading_env
source trading_env/bin/activate  # or trading_env\Scripts\activate on Windows
pip install pandas numpy matplotlib seaborn yfinance ta plotly jupyter scikit-learn lightgbm optuna
```

### Run Health Check
Open and execute `notebooks/NB00_Setup.ipynb` - this verifies all dependencies and system configuration.

### Data Download and Processing
Execute `notebooks/NB01_Data_Connector.ipynb` to download market data from configured sources.

### Strategy Development
Use `notebooks/NB02_Strategy_Template.ipynb` as the foundation for implementing new trading strategies.

### Backtesting
Run `notebooks/NB03_Backtester.ipynb` to validate strategies against historical data.

## Important Notes

- **This is an educational project** - all trading is for learning purposes
- **Always start with demo/paper trading** before considering live implementation
- **The notebooks are designed to be run sequentially** - each builds on previous setup
- **Risk management is critical** - the course emphasizes proper position sizing and risk control
- **Configuration is stored in `.env`** - never commit actual API credentials
- **Virtual environment must be active** before running any notebooks

## Trading API Integration

The framework is designed to work with **IG Markets API**:
- Demo environment available for learning
- Real trading capabilities (advanced users only)
- Requires API credentials in `.env` file
- Default configuration uses EUR/USD Mini contracts

## Machine Learning Components

Advanced optimization features in NB07:
- **Hyperparameter optimization** using Optuna
- **Feature engineering** for strategy parameters
- **Model persistence** in `models/` directory
- **Backtesting integration** for ML-driven strategies
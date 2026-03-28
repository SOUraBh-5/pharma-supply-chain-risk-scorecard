Pharma Supply Chain Risk Scorecard
Overview

The Pharma Supply Chain Risk Scorecard is a data-driven tool designed to assess, monitor, and mitigate risks within the pharmaceutical supply chain. By evaluating various risk factors—such as regulatory compliance, financial stability, and logistical reliability—this project provides a centralized dashboard for stakeholders to make informed procurement and distribution decisions.
Key Features

    Multi-Factor Scoring: Evaluates suppliers and routes based on Regulatory Risk, Quality Deviations, Financial Health, and Geopolitical Factors.

    Dynamic Risk Dashboard: Visualizes risk levels across different segments of the supply chain.

    Threshold Alerts: Automated notifications when a specific risk score exceeds predefined safety limits.

    Scenario Modeling: Simulates the impact of potential disruptions (e.g., port strikes, factory shutdowns) on the overall scorecard.

Tech Stack

    Language: Python

    Data Processing: Pandas, NumPy

    Visualization: Matplotlib, Seaborn / Plotly

    Analysis: Scikit-learn (if applicable for predictive scoring)

    Database: [e.g., SQLite / PostgreSQL]

Installation

    Clone the repository:
    Bash

    git clone https://github.com/SOUraBh-5/pharma-supply-chain-risk-scorecard.git
    cd pharma-supply-chain-risk-scorecard

    Create a virtual environment:
    Bash

    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`

    Install dependencies:
    Bash

    pip install -r requirements.txt

Usage

    Prepare Data: Place your supply chain datasets in the data/ directory.

    Run Analysis:
    Bash

    python main.py

    View Results: Check the output/ folder for generated CSV reports and visualization charts.

Project Structure
Plaintext

├── data/               # Raw and processed datasets
├── notebooks/          # Jupyter notebooks for EDA and prototyping
├── src/                # Source code for risk calculation modules
│   ├── scoring.py      # Core logic for risk score generation
│   └── utils.py        # Helper functions
├── tests/              # Unit tests
├── requirements.txt    # Project dependencies
└── README.md

Risk Parameters

The scorecard currently calculates risk based on the following weighted categories:
| Category | Metric | Weight |
| :--- | :--- | :--- |
| Regulatory | FDA/EMA Inspection History | 35% |
| Quality | Batch Failure Rate | 30% |
| Financial | Supplier Credit Rating | 20% |
| Logistics | Average Lead Time Variance | 15% |
Contributing

Contributions are welcome! Please follow these steps:

    Fork the Project.

    Create your Feature Branch (git checkout -b feature/NewFeature).

    Commit your Changes (git commit -m 'Add some NewFeature').

    Push to the Branch (git push origin feature/NewFeature).

    Open a Pull Request.

Contact

Sourabh Singh Chuphal  - sourabhchufal4141@gmail.com

Project Link: https://github.com/SOUraBh-5/pharma-supply-chain-risk-scorecard

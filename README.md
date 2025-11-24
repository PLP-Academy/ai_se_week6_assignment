# AI Future Directions Assignment

## Description

This project explores future directions in Artificial Intelligence through practical implementations and analyses across five key domains: Edge AI, IoT-based Smart Farming, Human-AI Collaboration, Personalized Medicine, and AI Ethics.

## Table of Contents

- [Installation](#installation)
- [Project Structure](#project-structure)
- [Tasks Overview](#tasks-overview)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd ai-future-directions
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Install Jupyter Notebook:
   ```bash
   pip install jupyter
   ```

## Project Structure

```
.
├── data/                 # Datasets organized by task
│   ├── waste_classification/
│   ├── crop_recommendation/
│   └── personalized_medicine/
├── models/               # Trained ML models
│   ├── task1/            # Edge AI models
│   ├── task2/            # IoT farming models
│   └── task4/            # Personalized medicine models
├── notebooks/            # Jupyter notebooks for implementations
│   ├── task1_edge_ai.ipynb
│   ├── task2_iot_farming.ipynb
│   └── task4_personalized_medicine.ipynb
├── reports/              # Analysis reports and documentation
│   ├── task3_human_ai_collaboration/
│   ├── task5_ethics/
│   ├── report_q1.md
│   └── report_q2.md
└── README.md
```

## Tasks Overview

### Task 1: Edge AI - Waste Classification
Implementation of AI models optimized for edge devices to classify waste materials in real-time.

### Task 2: IoT-based Smart Farming - Crop Recommendation
Development of IoT-integrated systems for intelligent crop recommendation and farming optimization.

### Task 3: Human-AI Collaboration
Analysis and recommendations for effective human-AI partnership frameworks.

### Task 4: Personalized Medicine
AI applications for genomic analysis and personalized treatment recommendations.

### Task 5: AI Ethics
Comprehensive examination of ethical considerations, bias mitigation, and regulatory compliance in AI systems.

## Usage

### Running Notebooks
For Tasks 1, 2, and 4:
1. Navigate to the `notebooks/` directory
2. Open the respective notebook in Jupyter:
   ```bash
   jupyter notebook task1_edge_ai.ipynb
   ```
3. Execute cells to run the analysis and model training

### Using Models
Pre-trained models are available in the `models/` directory:
- Load models using TensorFlow/PyTorch
- Refer to model-specific READMEs for deployment instructions

### Reading Reports
- Task 3 and 5 reports are in `reports/task3_human_ai_collaboration/` and `reports/task5_ethics/`
- General reports: `reports/report_q1.md`, `reports/report_q2.md`

## Dependencies

- Python 3.8+
- TensorFlow 2.x
- PyTorch
- scikit-learn
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Course instructors and mentors
- Open-source AI community
- Dataset providers - Kaggle
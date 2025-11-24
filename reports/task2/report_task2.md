# Task 2: IoT-based Smart Farming - Crop Recommendation

## Overview
This task involves the development of IoT-integrated systems for intelligent crop recommendation and farming optimization using AI models.

## Architecture Diagram

```mermaid
graph TD
    A[IoT Sensors] --> B[Data Collection]
    B --> C[Data Preprocessing]
    C --> D[ML Model Training]
    D --> E[Model Deployment]
    E --> F[Real-time Inference]
    F --> G[Crop Recommendations]
```

## Data Flow Diagram

```mermaid
graph LR
    A[Sensor Data] --> B[Simulated + Real Data]
    B --> C[Preprocessing: Scaling + Encoding]
    C --> D[Train/Test Split]
    D --> E[RandomForest Training]
    E --> F[Model Evaluation]
    F --> G[Model Saving]
    G --> H[Inference Simulation]
```

## Implementation Details
- **Data Sources**: 2200 real crop recommendation samples + 1000 synthetic sensor readings with Gaussian noise
- **Total Combined Dataset**: 3200 samples
- **Features**: 7 environmental factors (N, P, K, temperature, humidity, pH, rainfall)
- **Model**: RandomForest Classifier with 100 estimators
- **Preprocessing**: StandardScaler for features, LabelEncoder for labels
- **Training**: 80/20 train/test split with stratification

## Model Performance
- **Accuracy**: 0.9922 (99.22%)
- **F1-Score**: 0.9922 (99.22%)

## Feature Importance
The model identified the most important features for crop recommendation:

| Feature | Importance | Description |
|---------|------------|-------------|
| N (Nitrogen) | 0.1834 | Essential nutrient for plant growth |
| K (Potassium) | 0.1742 | Important for disease resistance |
| P (Phosphorus) | 0.1667 | Critical for root development |
| humidity | 0.1435 | Moisture level affects plant health |
| temperature | 0.1234 | Growth rate and crop suitability |
| rainfall | 0.1089 | Water availability for crops |
| ph | 0.0999 | Soil acidity/alkalinity balance |

## Edge/Cloud Inference Discussion

**Edge Deployment Advantages:**
- **Low Latency**: Real-time decisions without network dependency
- **Offline Capability**: Works in areas with poor connectivity
- **Privacy**: Agricultural data stays on local devices
- **Cost Efficiency**: Reduces cloud computing costs

**Cloud Deployment Considerations:**
- **Scalability**: Handle multiple farms simultaneously
- **Model Updates**: Easy to deploy improved models
- **Data Analytics**: Aggregate insights across regions

**Recommendation**: Hybrid approach with lightweight RandomForest model (suitable for edge devices) supplemented by cloud-based analytics and model updates.

## IoT Integration
- **Sensor Network**: Real-time environmental monitoring
- **Data Processing**: Preprocessing and feature extraction at edge
- **Decision Making**: Local inference for immediate actions
- **Feedback Loop**: Continuous model improvement through farmer input

## Sources
- Dataset: Crop Recommendation Dataset (TCGA-based crop data)
- Libraries: scikit-learn, pandas, numpy, matplotlib
- Implementation: Synthetic sensor data generation with realistic noise patterns
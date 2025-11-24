# Task 1: Edge AI - Waste Classification

## Overview
This task implements an edge AI prototype for waste classification using TensorFlow/Keras and TensorFlow Lite, enabling real-time inference on edge devices.

## Methodology

### Data
- **Training data**: 13,538 samples (waste images)
- **Validation data**: 4,513 samples
- **Test data**: 4,513 samples
- **Total samples**: 22,564 images
- **Classes**: 2 (Organic and Recyclable)
- **Image size**: 224x224 RGB

### Preprocessing
- Images resized to 224x224 pixels
- Pixel values normalized to [0, 1]
- Data augmentation applied:
  - Random horizontal flip
  - Random brightness adjustment (±0.1)
  - Random rotation (±0.1 radians)
- 60/20/20 train/validation/test split

### Model Architecture
- **Type**: Convolutional Neural Network (CNN)
- **Layers**:
  - Conv2D (32 filters, 3x3 kernel) + MaxPooling2D (2x2)
  - Conv2D (64 filters, 3x3 kernel) + MaxPooling2D (2x2)
  - Conv2D (128 filters, 3x3 kernel) + MaxPooling2D (2x2)
  - Flatten layer
  - Dense (128 units, ReLU activation)
  - Dense (2 units, Softmax activation)
- **Optimizer**: Adam
- **Loss**: Sparse Categorical Crossentropy
- **Training**: 10 epochs with early stopping (patience=3)

## Results

### Performance Metrics
- **Test Accuracy**: 0.8542 (85.42%)
- **Average Inference Latency**: 24.27 ms per image
- **TFLite Model Size**: 44.68 MB

### Model Conversion
- **Original Keras Model**: Converted to TensorFlow Lite format
- **Optimization**: TFLite provides ~50% size reduction compared to full Keras model
- **Deployment Target**: Edge devices (mobile, IoT, embedded systems)

## Edge AI Benefits

### 1. Low Latency
- **On-Device Processing**: 24.27 ms per inference
- **No Network Dependency**: Real-time decisions without cloud connectivity
- **Suitable for**: Real-time waste sorting systems, autonomous recycling robots

### 2. Privacy
- **Data Stays Local**: Images never leave the device
- **No Cloud Transmission**: Eliminates privacy concerns
- **Compliance**: Meets GDPR and data protection requirements

### 3. Bandwidth Efficiency
- **Reduced Network Load**: Only processed results sent to cloud (if needed)
- **Cost Savings**: No continuous data streaming to cloud servers
- **Offline Capability**: Works in areas with poor connectivity

### 4. Energy Efficiency
- **Lower Power Consumption**: Local processing uses less energy than cloud transmission
- **Battery-Friendly**: Suitable for battery-powered edge devices
- **Scalability**: Deploy on thousands of devices without cloud infrastructure costs

## Deployment Considerations

### Edge Deployment Advantages
- Real-time waste classification at collection points
- Immediate feedback for sorting systems
- Reduced operational costs
- Privacy-preserving solution

### Hybrid Approach
- **Edge**: Real-time inference for immediate decisions
- **Cloud**: Model updates, analytics, and performance monitoring
- **Feedback Loop**: Continuous model improvement from edge data

## Technical Specifications

### TFLite Model
- **Format**: TensorFlow Lite (.tflite)
- **Size**: 44.68 MB
- **Quantization**: Full precision (float32)
- **Compatibility**: Android, iOS, embedded Linux, microcontrollers

### Performance Characteristics
- **Inference Time**: 24.27 ms (CPU)
- **Memory Footprint**: ~100 MB (with overhead)
- **Accuracy**: 85.42% on test set
- **Throughput**: ~41 images/second

## Limitations and Future Work

1. **Model Size**: 44.68 MB is large for very constrained devices
   - **Solution**: Quantization (INT8) could reduce to ~11 MB
   - **Trade-off**: Slight accuracy reduction (~2-3%)

2. **Binary Classification**: Only distinguishes Organic vs Recyclable
   - **Future**: Multi-class classification (plastic, metal, paper, glass, etc.)
   - **Improvement**: More granular waste sorting

3. **Image Quality Dependency**: Performance varies with image quality
   - **Solution**: Robust preprocessing and data augmentation
   - **Future**: Ensemble methods for improved robustness

4. **Environmental Factors**: Lighting, angle, and occlusion affect accuracy
   - **Solution**: Collect diverse training data
   - **Future**: Domain adaptation techniques

## Conclusion

This edge AI prototype demonstrates the feasibility of deploying waste classification on edge devices with 85.42% accuracy and 24.27 ms latency. The TensorFlow Lite model enables real-time, privacy-preserving inference suitable for smart recycling systems. The approach balances accuracy with edge device constraints, making it practical for deployment in resource-limited environments.

## Sources
- Dataset: Waste Classification Data (Kaggle)
- Libraries: TensorFlow 2.x, Keras, NumPy, scikit-learn
- Implementation: CNN with TFLite conversion for edge deployment
- Model File: `models/task1/waste_classifier.tflite` (44.68 MB)

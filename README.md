# Operating Systems – AoL Project

## 1. Project Overview

This project investigates the relationship between Operating System concepts and GPU-based deep learning workloads through a series of experiments using the CIFAR-10 dataset and ResNet18 architecture.

The main focus is to analyze process management, concurrent execution, GPU parallel computing, memory utilization, and performance optimization.

## 2. Project Objectives

- Understand how Operating Systems manage computational workloads.
- Analyze concurrent execution using Python threads.
- Implement parallel execution using CUDA Streams.
- Evaluate GPU memory and system resource utilization.
- Optimize deep learning execution using Automatic Mixed Precision (AMP).
- Compare execution time and model validation performance.

## 3. Experimental Environment

| Component | Configuration |
|---|---|
| Platform | Google Colab |
| Programming Language | Python |
| Deep Learning Framework | PyTorch |
| GPU | NVIDIA Tesla T4 |
| CUDA | 13.0 |
| Dataset | CIFAR-10 |
| Model Architecture | ResNet18 |
| Batch Size | 32 |
| Training Epochs | 5 |
| Learning Rate | 0.0001 |
| Optimizer | Adam |
| Loss Function | Cross Entropy Loss |

## 4. Dataset and Model Preparation

The CIFAR-10 dataset contains 60,000 images across 10 object classes.

The dataset was divided into:
- Training: 45,000 images
- Validation: 5,000 images
- Testing: 10,000 images

Images were resized to 224 × 224 pixels and normalized using ImageNet normalization parameters.

The ResNet18 model was initialized with pretrained ImageNet weights, and its final classification layer was modified to support 10 output classes.

## 5. Implemented Experiments

### 5.1 Baseline Training

A single ResNet18 model was trained using standard FP32 precision as the baseline experiment.

### 5.2 Concurrent Execution

Two ResNet18 models were executed concurrently using Python threads.

The experiment was used to observe CPU thread scheduling and GPU resource sharing.

### 5.3 Parallel Execution

Two ResNet18 models were executed using Python threads and separate CUDA Streams to investigate GPU parallel execution.

### 5.4 Optimized Training with AMP

Automatic Mixed Precision (AMP) was implemented using FP16 autocasting and gradient scaling to improve computational efficiency.

## 6. Experimental Results

| Experiment | Models | Execution Time (s) | Peak VRAM (GB) | Best Validation Accuracy |
|---|---:|---:|---:|---:|
| Baseline | 1 | 762.83 | 0.895 | 94.38% |
| Concurrent | 2 | 1527.65 | 1.929 | 94.16% |
| Parallel | 2 | 1492.91 | 1.957 | 94.00% |
| Optimized AMP | 1 | 538.17 | 1.053 | 94.34% |

### Performance Analysis

The AMP optimization reduced execution time from 762.83 seconds to 538.17 seconds, representing a 29.45% reduction compared with baseline training.

The optimized model achieved 94.34% validation accuracy, with only a 0.04 percentage-point difference from the baseline.

The parallel experiment showed higher GPU memory utilization and did not provide a shorter execution time than baseline training. This demonstrates that GPU parallel execution does not automatically guarantee performance improvement.

## 7. Final Model Evaluation

The optimized AMP model was evaluated using the CIFAR-10 test dataset.

- Test Accuracy: 93.54%
- Test Samples: 10,000
- Total Inference Time: 23.64 seconds
- Average Inference Time: 2.36 milliseconds per image

## 8. Project Progress

### Completed
- Dataset preparation and preprocessing.
- ResNet18 model implementation.
- Baseline training.
- Concurrent execution using Python threads.
- Parallel execution using CUDA Streams.
- AMP-based optimization.
- GPU memory and execution-time monitoring.
- Model evaluation and experimental comparison.

### In Progress
- Operating System architecture analysis.
- Synchronization mechanisms and resource coordination.
- Failure handling and error recovery.
- Final technical documentation and report.

## 9. Repository Structure

```text
AoL-Operating-Systems/
│
├── README.md
├── AoL_Operating_System_Experiment.ipynb
│
├── results/
│   ├── baseline_results.csv
│   ├── concurrent_results.csv
│   ├── parallel_results.csv
│   └── optimized_results.csv
│
└── documentation/
    └── OS_GPU_Architecture.png
```

## 10. Project Status

The primary deep learning experiments have been completed. Further work focuses on Operating System analysis, synchronization, failure handling, and final report preparation.

---

**Course:** COMP6716031 – Operating Systems  
**Academic Year:** 2026/2027  
**Semester:** 5

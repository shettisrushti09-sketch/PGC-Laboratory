# Experiment 8: Mixed Precision Model Training

**KLE Technological University**

## 1. Aim

To train a small neural network on a GPU using standard FP32 precision and reduce training time using Automatic Mixed Precision (AMP) and batch size tuning.

## 2. Overview

This experiment demonstrates GPU-based neural network training using PyTorch. It compares standard FP32 training with Automatic Mixed Precision (AMP), which combines FP16 and FP32 computations to improve computational efficiency.

The experiment also investigates how different batch sizes affect training time, GPU memory consumption and model accuracy.

The main objectives are:

- Train a convolutional neural network using GPU acceleration.
- Measure training time, test accuracy and peak GPU memory.
- Implement Automatic Mixed Precision using PyTorch.
- Compare FP32 and AMP training performance.
- Evaluate different batch sizes.
- Identify the largest batch size that fits in GPU memory.

## 3. Technologies Used

- Python
- PyTorch
- Torchvision
- CUDA
- NVIDIA GPU
- Matplotlib
- Pandas
- nvidia-smi

## 4. Dataset

**CIFAR-10** is the default dataset used in this experiment. MNIST can also be used as a smaller alternative for faster execution.

The dataset is loaded and transferred to the GPU for training and evaluation.

## 5. Repository Structure

```text
PGC--EXP-8/
│
├── data/
│   └── results.csv
│
├── docs/
│   └── Experiment_7_Mixed_Precision_Lab_Manual.pdf
│
├── images/
│   ├── 01_lab_common_setup.png
│   ├── 02_step2_fp32_batch128.png
│   ├── 03_step3_see_autocast.png
│   ├── 04_step3_amp_batch128.png
│   ├── 05_step4_sweep_fp32_32_to_256.png
│   ├── 06_step4_sweep_amp_32_to_256.png
│   ├── 07_step4_sweep_512_to_2048.png
│   ├── 08_step4_sweep_4096.png
│   ├── 09_step4_sweep_8192_amp.png
│   ├── 10_step5_compare_table.png
│   ├── 11_step5_compare_improvements.png
│   ├── amp_speedup_and_memory_savings.png
│   ├── batch_scaling_time_and_memory.png
│   ├── comparison.jpg
│   └── performance_comparison_dashboard.png
│
├── scripts/
│   └── generate_charts.py
│
├── src/
│   ├── lab_common.py
│   ├── step0_check.py
│   ├── step2_fp32.py
│   ├── step3_amp.py
│   ├── step3_see_autocast.py
│   ├── step4_batch_sweep.py
│   └── step5_compare.py
│
└── README.md
```

## 6. Experiment Workflow

### Step 0: GPU Setup and Verification

- Check NVIDIA GPU availability using `nvidia-smi`.
- Verify the PyTorch and CUDA installation.
- Record GPU name, memory, compute capability and Tensor Core availability.

### Step 1: Dataset and Model Setup

- Load the CIFAR-10 dataset.
- Define a convolutional neural network.
- Create shared training and evaluation functions.
- Prepare the common code for subsequent experiments.

### Step 2: FP32 Baseline Training

- Train the neural network using standard FP32 precision.
- Measure average epoch time, total training time, test accuracy and peak GPU memory.
- Save the experimental results.

### Step 3: Automatic Mixed Precision

- Examine how PyTorch autocast works.
- Enable AMP using `torch.autocast`.
- Use `GradScaler` to help prevent gradient underflow.
- Compare AMP performance with the FP32 baseline.

### Step 4: Batch Size Experimentation

- Test different batch sizes: 32, 64, 128 and 256.
- Measure training time and GPU memory usage.
- Identify the largest batch size that fits in GPU memory.

### Step 5: Performance Comparison

- Compare FP32 and AMP results.
- Calculate speed-up and memory savings.
- Generate performance comparison charts.
- Identify the more efficient training configuration.

## 7. Experiment Screenshots

The following screenshots document the experiment execution.

### 7.1 Environment Setup

![GPU and environment setup](images/01_lab_common_setup.png)

### 7.2 FP32 Baseline Training

![FP32 baseline training](images/02_step2_fp32_batch128.png)

### 7.3 Automatic Mixed Precision

**Autocast demonstration**

![Autocast demonstration](images/03_step3_see_autocast.png)

**AMP training**

![AMP training](images/04_step3_amp_batch128.png)

### 7.4 Batch Size Experiments

**FP32 batch size sweep**

![FP32 batch sweep](images/05_step4_sweep_fp32_32_to_256.png)

**AMP batch size sweep**

![AMP batch sweep](images/06_step4_sweep_amp_32_to_256.png)

**Larger batch size experiments**

![Larger batch size experiment](images/07_step4_sweep_512_to_2048.png)

![Additional batch size experiment](images/08_step4_sweep_4096.png)

![AMP batch size experiment](images/09_step4_sweep_8192_amp.png)

### 7.5 Comparison Results

**Performance comparison table**

![Performance comparison table](images/10_step5_compare_table.png)

**Performance improvements**

![Performance improvements](images/11_step5_compare_improvements.png)

## 8. Performance Visualizations

The following charts provide additional visual comparisons of training time, GPU memory usage and AMP improvements.

### AMP Speed-up and Memory Savings

![AMP speedup and memory savings](images/amp_speedup_and_memory_savings.png)

### Batch Scaling: Time and Memory

![Batch scaling time and memory](images/batch_scaling_time_and_memory.png)

### FP32 and AMP Comparison

![FP32 and AMP comparison](images/comparison.jpg)

### Performance Comparison Dashboard

![Performance comparison dashboard](images/performance_comparison_dashboard.png)

## 9. Results and Analysis

The experiment evaluates the following metrics:

| Metric | Description |
|---|---|
| Average epoch time | Average time taken per training epoch, excluding the first warm-up epoch |
| Total training time | Total time spent in training |
| Final test accuracy | Accuracy achieved on the test dataset |
| Peak GPU memory | Maximum GPU memory allocated during training |
| Speed-up | FP32 average epoch time divided by AMP average epoch time |
| Memory savings | Percentage reduction in peak GPU memory with AMP |

The recorded experimental results are stored in:

`data/results.csv`

### FP32 vs AMP

The comparison is performed at batch size 128 using the recorded results.

### Batch Size Comparison

The experiment compares FP32 and AMP at different batch sizes to observe their effect on execution time, memory usage and accuracy.

Actual values should be taken from `results.csv`.

## 10. Important Concepts

**FP32:** Standard 32-bit floating-point precision used for model computations.

**FP16:** 16-bit floating-point precision that requires less memory and can provide faster computations on supported GPUs.

**Automatic Mixed Precision (AMP):** Uses a combination of FP16 and FP32 operations to improve training efficiency.

**Autocast:** Automatically selects appropriate precision for supported operations.

**GradScaler:** Scales the loss during backward propagation to reduce the risk of gradient underflow.

**Batch Size:** Number of training samples processed in one iteration.

**Tensor Cores:** Specialized NVIDIA GPU hardware units designed to accelerate supported matrix operations.

## 11. Discussion Questions

The experiment addresses the following questions:

1. Which provided the bigger benefit: mixed precision or increasing the batch size?
2. Why did accuracy remain almost the same when many calculations used FP16?
3. What is the purpose of GradScaler?
4. Why can a small batch size underutilize the GPU?
5. How can mixed precision reduce cloud GPU training costs?

Answers should be supported by the experimental results.

## 12. Conclusion

This experiment demonstrates GPU-based neural network training using standard FP32 precision and Automatic Mixed Precision. It evaluates how mixed precision and batch size tuning affect training time, GPU memory consumption and model accuracy. The experiment highlights the importance of optimizing GPU resources while maintaining model performance.

## 13. Reference

**Lab Manual:** Experiment 7 – Mixed Precision Model Training, KLE Technological University.


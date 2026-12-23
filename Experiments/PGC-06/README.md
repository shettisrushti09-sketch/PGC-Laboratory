# Experiment 6: CUDA Memory Optimization
**Course:** Parallel & GPU Computing Lab  
**Experiment No.:** 6   
**GPU:** NVIDIA GeForce RTX 5060 Ti  
**Compute Capability:** 12.0

---

## 1. Introduction

GPU memory optimization plays an important role in improving the performance of parallel applications. This experiment explores different CUDA memory access techniques and their impact on GPU execution performance.

The experiment focuses on matrix transpose, coalesced memory access, shared memory optimization, bank conflict avoidance, and CUDA matrix multiplication.

## 2. Objectives

- Understand CUDA global memory access patterns.
- Compare coalesced and uncoalesced memory access.
- Implement matrix transpose using CUDA.
- Optimize memory access using shared memory.
- Understand shared memory bank conflicts and padding.
- Implement CUDA matrix multiplication.
- Evaluate and compare GPU performance.

## 3. Hardware and Software Specifications

### Hardware Configuration

| Component | Specification |
|---|---|
| GPU | NVIDIA GeForce RTX 5060 Ti |
| Compute Capability | 12.0 |
| Architecture | NVIDIA GPU |

### Software Requirements

- Microsoft Windows
- NVIDIA CUDA Toolkit
- NVIDIA CUDA Compiler (NVCC)
- C/C++ development environment

## 4. Implementation Details

### Part A: Matrix Transpose

Two approaches are implemented:

**1. Uncoalesced Memory Access**

- Implements straightforward matrix transpose.
- Demonstrates inefficient global memory access patterns.
- Helps understand the performance impact of uncoalesced memory transactions.

**2. Coalesced Memory Access**

- Uses optimized global memory access patterns.
- Improves memory transaction efficiency.
- Demonstrates the benefits of memory coalescing.

### Part B: Shared Memory Optimization

Shared memory is used to optimize matrix transpose.

Techniques include:

- Shared memory tiling.
- Thread synchronization using `__syncthreads()`.
- Efficient global memory access.
- Padding to reduce shared memory bank conflicts.

### Part C: CUDA Matrix Multiplication

CUDA parallelism is used to perform matrix multiplication.

The implementation demonstrates:

- Thread and block organization.
- Parallel GPU computation.
- Execution time measurement.
- Performance evaluation.

## 5. Compilation and Execution

### Compilation

Compile the CUDA source file using NVIDIA CUDA Compiler:

```bash
nvcc -O2 -o exp6.exe exp6.cu
```

### Execution

Run the generated executable:

```bash
exp6.exe
```

## 6. Experimental Results

The experiment evaluates different CUDA memory optimization techniques and their impact on GPU execution performance.

### Matrix Transpose Performance

| Implementation | Execution Time |
|---|---|
| Uncoalesced | Refer to execution output |
| Coalesced | Refer to execution output |

### Shared Memory Optimization

The shared memory implementation demonstrates the benefits of tiled memory access and padding for reducing bank conflicts.

### Matrix Multiplication

GPU execution performance is evaluated using the implemented CUDA matrix multiplication kernel.

*Detailed benchmark measurements can be added using the recorded execution output.*

## 7. Output Screenshots

The following screenshots document the experimental execution and CUDA performance results.

### 7.1 Experiment Execution – Run 1
![Experiment Run 1](screenshots/run1_output.png)
### 7.2 Experiment Execution – Run 2
![Experiment Run 2](screenshots/run2_output.png)
### 7.3 Experiment Execution – Run 3
![Experiment Run 3](screenshots/run3_output.png)

## 8. Performance Analysis

The experiment demonstrates the importance of efficient GPU memory management.

Key observations:

1. Coalesced memory access improves global memory transaction efficiency.
2. Uncoalesced memory access can reduce GPU performance.
3. Shared memory allows threads to reuse data efficiently.
4. Padding helps reduce shared memory bank conflicts.
5. CUDA performance depends on both computation and memory access efficiency.

## 9. Conclusion

This experiment demonstrates different CUDA memory optimization techniques using matrix transpose and matrix multiplication.

The comparison of uncoalesced and coalesced memory access highlights the importance of efficient global memory transactions. Shared memory tiling and padding demonstrate how GPU memory behavior can be optimized to improve computational efficiency.

Overall, the experiment provides practical understanding of CUDA memory hierarchy, memory coalescing, shared memory, and GPU performance optimization.

## 10. Repository Structure

```text
pgc-exp6/
│
├── exp6.cu
│
├── screenshots/
│   ├── run1_output.png
│   ├── run2_output.png
│   └── run3_output.png
│
├── .gitignore
└── README.md
```

---

**Course:** Parallel & GPU Computing Lab  
**Experiment:** 6 – CUDA Memory Optimization  
**Author:** Srushti  
**GPU:** NVIDIA GeForce RTX 5060 Ti

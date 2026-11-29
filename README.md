<img width="960" height="540" alt="LBYARCH_FINAL_VID_MP2-Cover" src="https://github.com/user-attachments/assets/41f9722b-156d-4eb4-8c7a-9180786b1080" />


# x86-to-C Interface Programming Project: SAXPY Kernel

An x86-to-C interface programming project implementing the single-precision **SAXPY** (`A * X + Y`) vector operation in both **C** and **x86-64 Assembly** using functional scalar SIMD registers and scalar SIMD floating-point instructions, complete with 30-run kernel benchmarking and numerical correctness verification.

---

## Group Members
* **Mr. Jensel John Espada**
* **Mr. John Benedict Garcia**

---

## Professor
* **Mr. Jonathan Cempron**

---

## Project Overview

The kernel computes the single-precision SAXPY operation across vectors of length `n`:

<p align="center">
  <strong>Z[i] = A &middot; X[i] + Y[i]</strong>
</p>

### Key Specifications
* **Inputs:**
  * `n` (`int`): Length of the vectors.
  * `A` (`float`): Single-precision floating-point scalar multiplier.
  * `X`, `Y` (`float*`): Single-precision floating-point input vectors.
* **Output:**
  * `Z` (`float*`): Single-precision floating-point output vector storing the computed results, with the **first 10 elements** displayed for both the C and x86-64 implementations.
* **x86-64 SIMD Requirement:**
  * Implemented using functional scalar SIMD registers (`XMM0`, `XMM1`, etc.) and scalar SIMD floating-point instructions (`MOVSS`, `MULSS`, `ADDSS`).
* **Benchmarking & Verification:**
  * Only the kernel execution portion is timed across **30 runs** per vector size (n = 2<sup>20</sup>, n = 2<sup>24</sup>, and n = 2<sup>28</sup>) to compute average execution time.
  * The x86-64 assembly kernel output is validated against the C kernel ("sanity check" reference) to confirm numerical correctness.

---

## Comparative Execution Time & Performance Analysis

### Average Execution Time (30 Runs)

| Vector Size (`n`) | C Kernel Avg. Time (ms) | x86-64 Assembly Kernel Avg. Time (ms) | x86-64 Assembly Vs C Time Comparison |
| :--- | :---: | :---: | :---: |
| **2<sup>20</sup>** ($1,048,576$) | `[3.1000 ms]` | `[5.4333 ms]` | `[1.7527x]` slower |
| **2<sup>24</sup>** ($16,777,216$) | `[49.9667 ms]` | `[79.6333 ms]` | `[1.5937x]` slower|
| **2<sup>28</sup>** ($268,435,456$) | `[836.7667 ms]` | `[1216.1000 ms]` | `[1.4533x]` slower|

*Note: Our RAM was unable to handle n=2<sup>30</sup>, so we opted for n=2<sup>28</sup> instead.*

### Performance Analysis

On average of the three vector sizes, the *x86-64 assembly language* performed **0.67×** slower than the *C program*. 

<ins>[Some](https://blogs.sw.siemens.com/embedded-software/2013/02/18/why-c-is-faster-than-assembly/)</ins> <ins>[resources](https://www.quora.com/Why-is-programming-in-C-considered-easier-and-more-efficient-than-assembly-even-though-assembly-is-a-simpler-language)</ins> suggest the idea of making use of all the bits in an SIMD register, and performing multiple computations in a single pass of a loop. Our implementation in assembly only computes one vector element per pass of a loop, and thus is unoptimal. On the other hand, modern C compilers have gotten more optimized over the years and are easily able to generate more "optimal" assembly code during compilation.

<sub>p.s: the idea was also mentioned by sir in class in passing!!</sub>

---

## Program Output & Correctness Check

### 1. Vector Size = 2<sup>20</sup> with Correctness Check

![Results of Vector Size = 2^20](images/n20.png)

### 2. Vector Size = 2<sup>24</sup> with Correctness Check

![Results of Vector Size = 2^24](images/n24.png)

### 3. Vector Size = 2<sup>28</sup> with Correctness Check

![Results of Vector Size = 2^28](images/n28.png)



## Video Walkthrough

Watch the 5–10 minute walkthrough covering our C and x86-64 source code, compilation setup in Visual Studio, and live program execution:

* **[Watch the Demo Video Here! (YouTube Link)](https://youtu.be/7EuMiPvd7W8?si=-bPE4Eac8YfJRIIb)**

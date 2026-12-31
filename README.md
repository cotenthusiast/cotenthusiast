<img align="right" src="koi/koi.gif" width="160" alt="My koi" />

I'm Karl, a second-year Computer Science student at Queen's University Belfast, graduating in 2029.
 
I'm interested in low-level programming and performance engineering, particularly in the context of ML systems. I've been spending more time writing C++ and experimenting with how memory layout and hardware affect the performance of numerical code.
 
My solo paper, [Amadeus](https://arxiv.org/abs/2609.35835), was recently accepted to the Findings of AAMAS 2027, and I'll be presenting it in Hanoi in May.
 
[LinkedIn](https://www.linkedin.com/in/karl-hanna-88919a396/) · [ORCID](https://orcid.org/0009-0000-0016-6121) · [arXiv](https://arxiv.org/a/hanna_k_1)
 
---
 
## [CoTorch](https://github.com/cotenthusiast/cotorch)
 
An experimental machine learning framework with a C++ core and Python bindings, built from scratch. You can install it with `pip install cotorch`.
 
Having trained a transformer in PyTorch, I wanted to understand what it would take to build the machinery underneath it.
 
So far, I've implemented:
 
- **[CPU matrix multiplication kernels](https://github.com/cotenthusiast/cotorch/blob/main/cpp/src/matmul.cpp)** using naive multiplication, IKJ loop reordering and cache blocking. The IKJ kernel reaches 38.3 GFLOP/s on 1024×1024 matrices, a 68× speedup over my naive baseline (single-threaded, `-O3 -march=native`). There is also an optional OpenBLAS kernel to compare against.
- **[Tensor abstraction](https://github.com/cotenthusiast/cotorch/blob/main/cpp/src/tensor.cpp)** with shared storage, shapes, strides and offsets, supporting zero-copy views, broadcasting, element-wise operations, reductions and matrix multiplication, with Python bindings and NumPy interoperability.
- **[Reverse-mode autograd](https://github.com/cotenthusiast/cotorch/blob/main/cpp/src/autograd.cpp)** that records operations as they run and works backwards through the graph, covering element-wise operations, reductions, views and batched matrix multiplication, all with broadcasting.
- **[Cross-entropy](https://github.com/cotenthusiast/cotorch/blob/main/src/cotorch/functional.py) and [optimisers](https://github.com/cotenthusiast/cotorch/blob/main/src/cotorch/optim.py)** (SGD and Adam), written in Python on top of the C++ core.
- **Faster element-wise operations.** Between 0.1.0 and 0.2.0, a training step on a small network went from 24.7 ms to 0.94 ms (26×, single-threaded), mostly from changing how these operations step through memory.
 
I've used it to train a neural network on Fashion-MNIST to 89.0% validation accuracy, close to the 89.1% I got from [the version I wrote in NumPy](https://github.com/cotenthusiast/neural-network-from-scratch) in February. The results are in [corollary](https://github.com/cotenthusiast/corollary), a repo of short results that follow directly from CoTorch.

Next is a small transformer.
 
The longer-term goal is to reproduce [Amadeus](https://github.com/cotenthusiast/amadeus-counterpoint), my 77.8M-parameter chess transformer, using my own framework.
 
I'm also interested in LLM inference systems, particularly KV cache management, request scheduling and continuous batching.
 
---
 
## High-performance computing
 
### CIUK 2026 Student Cluster Challenge
 
Our team at Queen's University Belfast placed **first out of 13 UK university teams** in the qualifiers and **fourth overall** at the national finals in Manchester, sharing first place with Warwick in one of the challenges.
 
My work included:
 
- Tuning MPI/OpenMP configurations for HPL on EPCC's Cirrus supercomputer, reaching **16.69 TFLOP/s**, a 22% improvement over baseline.
- Characterising hardware performance on DINE and DINE2 using LIKWID to establish baselines for lattice QCD simulations.
- Setting up a reproducible ML environment on UCL's Condenser cloud for sensitive-data analysis.
 
---
 
## Research
 
### [Amadeus Counterpoint](https://github.com/cotenthusiast/amadeus-counterpoint) · *What happens when models of people meet?*
 
If you model two people separately, each learned only from their interactions with *other* people, can you put the models together and reproduce how they interact with **each other**?
 
I explored this using chess, modelling eight elite players and holding out their direct encounters during training.
 
I trained a 77.8M-parameter transformer from scratch, implemented three player personalisation methods and simulated 3.36 million games. I evaluated the resulting interactions against 1,609 held-out games across all 28 player pairs.
 
Player-specific representations improved win/draw/loss distributions for 22 of 28 pairs, while candidate move reranking improved opening distributions for 27 of 28.
 
**Python · PyTorch · SLURM**  
[Preprint](https://arxiv.org/abs/2609.35835) · Independent research · Accepted to Findings of AAMAS 2027
 
### [ChoiceBench](https://github.com/cotenthusiast/choicebench) · *A model can be accurate without being consistent*
 
If an LLM changes its answer when you rearrange the options of a multiple-choice question, what does its accuracy actually measure?
 
I built a configurable, asynchronous evaluation framework supporting multiple answering strategies, hosted and local inference, caching and resumable experiments.
 
We evaluated four language models on 2,312 questions across two benchmarks and ten experimental conditions. Reducing sensitivity to answer order did not reliably improve accuracy. The two properties can diverge, even under methods designed to eliminate positional bias.
 
**Python · PyTorch · Hugging Face · vLLM · SLURM**  
[Preprint](https://arxiv.org/abs/2608.11947) · First author, with Chen Feng
 
---
 
### Earlier implementations
 
- [mini-gpt](https://github.com/cotenthusiast/mini-gpt)
- [BPE tokenizer](https://github.com/cotenthusiast/BPE-tokenizer)
- [Neural network in NumPy](https://github.com/cotenthusiast/neural-network-from-scratch)

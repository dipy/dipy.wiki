# Introduction to DIPY

DIPY is a free and open-source software library for the analysis of 3D/4D+ imaging in Python. It contains generic methods for spatial normalization, signal processing, machine learning, statistical analysis, and visualization of medical images. Additionally, it contains specialized methods for computational anatomy including diffusion, perfusion, and structural imaging. DIPY has many users from computational neuroanatomy and the medical data science field. DIPY is an international project which brings together scientists across labs and countries to share their state-of-the-art code and expertise in the same codebase, accelerating scientific research in medical imaging. DIPY is participating in GSoC this year for the 7th time.

# How to become a part of DIPY's Google Summer of Code 2023

GSoC is a program that allows students to learn by contributing to an open-source project while receiving a fellowship from Google, and mentorship from open-source software developers. For details about this year's GSoC, please refer to [this page](https://summerofcode.withgoogle.com/). 

Before considering becoming part of the DIPY GSoC, please read about our expectations.

All participants should have basic knowledge of scientific computing and development in Python. For a comprehensive introduction to these topics, please refer to the book [Effective Computation in Physics](http://shop.oreilly.com/product/0636920033424.do) by Katy Huff and Anthony Scopatz. However, you should be already familiar with data analysis using Python and Numpy before applying.

Be happy to ask questions directly in our:

- Gitter channel https://gitter.im/nipy/dipy
- Forum https://github.com/dipy/dipy/discussions

# Advice

Potential candidates should take a look at the guidelines on how to [contribute to DIPY](https://github.com/dipy/dipy/blob/master/CONTRIBUTING.md). Making a small enhancement/bugfix/documentation fix/etc to DIPY already before applying for the GSoC can help you get some idea how things would work during the GSoC. The fix does not need to be related to your proposal. We have and will continue adding some beginner-friendly issues in Github. You can see some of them [here](https://github.com/dipy/dipy/issues).

# Projects


## Add mutual information for non-rigid registration 

**Description:** Currently mutual information (MI) similarity metric is available only for affine registration and not nonrigid registration. The student will need to implement, compare and test MI for nonrigid registration. The existing implementation provides examples for SSD and Expectation Maximization metrics. The MI method is expected to work slightly better than our existing EM method for multimodal images. This project will focus on multimodal images. If time is permitted the student can also investigate a tensor based metric for registration.

**Difficulty:** Beginner

**Time:** Half time

**Skills required:** Familiarity with registration algorithms, Python, Cython or C/C++.

**Mentors:** Serge Koudoro, Jong Sung Park (contact via github discussion)


## Generalized along tract analysis of fiber orientation dispersion

**Description:** 

Modeling the fiber orientation dispersion (OD) in the brain’s white matter (WM) has been one of the long-standing goals of diffusion MRI (dMRI). The must common way to estimate OD is to apply biophysical models to diffusion MRI data acquired with multiple b-values (multi-shell acquisitions). Nevertheless, a vast amount of clinical dMRI data currently available worldwide is acquired using a single b-value (single-shell acquisitions). In this project, the student will need to implement OD estimation algorithms compatible to both single-shell and multi-shell acquisitions. These implementations should be integrated with the current reconstruction procedures in the Diffusion in Python (DIPY) library and they should be compatible with DIPY's unique along tract analysis.
 
**Difficulty:** Intermediate

**Time:** Full time

**Skills required:** Familiarity with Python, experience with diffusion MRI with be a plus.

**Mentors:** Rafael Neto Henriques, Julio Villalón  (contact via github discussion)

## Correlation Tensor Magnetic Resonance Imaging

**Description:** 

Typical diffusion MRI techniques uses different phenomenological and mechanistic models to infer microscopic tissue properties from conventional diffusion MRI acquisitions. Recent studies show, however, that advanced diffusion encoding sequences can provide unique information not accessible from more conventional acquisition approaches. In this project, the student will implement a recently proposed diffusion MRI technique for advanced diffusion MRI acquisitions, termed the Correlation Tensor Magnetic Resonance Imaging. This technique allows the estimation of specific sources of tissue non-Gaussian diffusion free from tissue model assumptions. 
 
**Difficulty:** Intermediate

**Time:** Full time

**Skills required:** Familiarity with Python, experience with diffusion MRI with be a plus.

**Mentors:** Rafael Neto Henriques  (contact via github discussion)

## GPU parallelization of DIPY algorithms

**Description:** We have multiple versions of GPU parallelized algorithms. The project will be bringing those together in a common framework and adding new methods as well. For example, we currently have cudipy and GPU streamlines. A unified framework is required. In addition, we will need to parallelize some algorithms such as those used for probabilistic tractography and nonrigid registration.

**Difficulty:** Intermediate

**Time:** Full time

**Skills required:** CUDA, C/C++, Python

**Mentors:** Jongsung Park, Serge Koudoro (contact via github discussion)
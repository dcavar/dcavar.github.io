---
title:	Quantum Computing SDKs Documentation
layout:	post
author:	Damir Cavar
date:	2026-12-24 09:00:00 -0400
description: "Overview and decision guide for Quantum Computing SDKs, libraries, simulators, and cloud platforms including Qiskit, Cirq, PennyLane, CUDA-Q, TKET, Braket, and lambeq."
keywords: "Quantum Computing, Quantum SDK, Qiskit, Cirq, PennyLane, CUDA-Q, Amazon Braket, TKET, Bloqade, Pulser, lambeq, Quantum Software, Quantum AI"
permalink:	2026-12-24-Quantum_Computing_SDKs_Documentation
categories:	Code
tags:	Quantum-Computing SDK Quantum-Software Quantum-AI Qiskit Cirq PennyLane CUDA-Q
---

# Quantum Computing SDKs Documentation

(C) 2026 by [Damir Cavar](https://damir.cavar.me/)

I published an overview of Software Development Kits (SDKs), libraries, and platforms for Quantum Computing on the [Quantum AI Lab](https://quantum-computing-lab.org/) website:

**[Quantum SDKs and Platforms](https://quantum-computing-lab.org/SDKs/)**

The overview groups the SDKs by area and links to the project websites, the GitHub repositories, and local notes with more details. It covers:

- General-purpose frameworks, for example Qiskit, Cirq, PennyLane, and NVIDIA CUDA-Q
- High-level languages and algorithm design, for example Microsoft QDK (Q#), Classiq, Eclipse Qrisp, and Quantinuum TKET and Guppy
- Cloud platforms, for example Amazon Braket and qBraid
- Hardware vendor SDKs, for example D-Wave Ocean, Rigetti pyQuil, and the IQM SDK
- Neutral atoms and photonics, for example Bloqade, Pulser, Perceval, and Piquasso
- Quantum Machine Learning and Quantum NLP, for example TensorCircuit-NG, TensorFlow Quantum, and lambeq
- Chemistry and variational algorithms, for example OpenFermion and Tequila
- Compilation, optimization, and verification, for example BQSKit, PyZX, and the Munich Quantum Toolkit (MQT)
- Fault tolerance and error handling, for example Stim, Qualtran, and Mitiq
- Simulators, for example Qulacs, QuEST, and QuTiP
- Control electronics and integration with High-Performance Computing (HPC)

A quick decision guide helps with selecting an SDK for a specific goal. The overview also lists outdated SDKs that should be avoided in new projects, and package names that have been replaced since older tutorials were written.

The versions and dates in the overview were checked on the 22nd of December 2026. SDKs in this field change quickly, so please check the linked project pages for the current state. Send your suggestions for corrections and additions to me.

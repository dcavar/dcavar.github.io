---
title:	Quantum Systems in the USA and in Europe
layout:	post
author:	Damir Cavar
date:	2026-12-01 09:06:00 -0400
description: "Comparative report on commercial quantum computing hardware, cloud execution costs, transpilation overhead, on-premise TCO, 5-year break-even ROI, and university deployments in the USA and Europe."
keywords: "Quantum Computing, Quantum Hardware, USA, Europe, IQM, AQT, PASQAL, QuiX, IBM Quantum, Rigetti, IonQ, Quantinuum, QuEra, Cloud Pricing, On-Premise TCO, Universities"
permalink:	2026-12-01-Quantum_Systems_USA_Europe
categories:	Report
tags:	Quantum-Systems USA Europe Universities
---

# Quantum Systems in the USA and in Europe

## A comparison of available systems and services

(C) 2026 by [Damir Cavar](https://damir.cavar.me/) with the help of [Google Gemini](https://gemini.google.com/app)

This report was created on the 1st of December 2026. The data reported below is the data available in online documents at that time.

There is no guarantee for absolute correctness in this report. Send your suggestions for corrections to me.

<!-- inline-toc -->
**Contents**

- [A comparison of available systems and services](#a-comparison-of-available-systems-and-services)
- [Europe](#europe)
  - [Key Distinction in Hardware Type](#key-distinction-in-hardware-type)
  - [Architectural Trade-offs at a Glance](#architectural-trade-offs-at-a-glance)
  - [Transpilation Overhead and Cloud Execution Costs](#transpilation-overhead-and-cloud-execution-costs)
    - [1. Transpilation Overhead by Architecture](#1-transpilation-overhead-by-architecture)
    - [2. Cloud Execution Costs (Verified Rates & 10,000-Shot Baseline)](#2-cloud-execution-costs-verified-rates--10000-shot-baseline)
  - [Key Cost & Performance Takeaways](#key-cost--performance-takeaways)
  - [On-premise Acquisition Costs](#on-premise-acquisition-costs)
  - [Ongoing Total Cost of Ownership (TCO) Considerations](#ongoing-total-cost-of-ownership-tco-considerations)
  - [Financial Break-even over a 5-year hardware Lifecycle](#financial-break-even-over-a-5-year-hardware-lifecycle)
    - [1. Financial Break-Even Analysis (5-Year Lifecycle)](#1-financial-break-even-analysis-5-year-lifecycle)
    - [2. Time & Volume Realities: When Does Buying Make Sense?](#2-time--volume-realities-when-does-buying-make-sense)
    - [3. Non-Financial Advantages: Education & Research Output](#3-non-financial-advantages-education--research-output)
      - [Research Output Advantages](#research-output-advantages)
      - [Educational & Workforce Advantages](#educational--workforce-advantages)
- [USA](#usa)
  - [1. U.S. Vendors: On-Premise Sales vs. Online Cloud Services](#1-us-vendors-on-premise-sales-vs-online-cloud-services)
  - [2. Technical Specifications Comparison](#2-technical-specifications-comparison)
  - [3. Exact Transpilation Overhead & Cloud Execution Costs](#3-exact-transpilation-overhead--cloud-execution-costs)
    - [Transpilation Overhead by Architecture](#transpilation-overhead-by-architecture)
    - [Verified Cloud Execution Costs (10,000-Shot Single-Circuit Baseline)](#verified-cloud-execution-costs-10000-shot-single-circuit-baseline)
    - [4. On-Premise Acquisition Costs (CapEx)](#4-on-premise-acquisition-costs-capex)
    - [5. 5-Year Ownership ROI & Break-Even Analysis](#5-5-year-ownership-roi--break-even-analysis)
  - [Key Takeaways for U.S. Buyers](#key-takeaways-for-us-buyers)
  - [6. Strategic, Educational & Research Advantages in the U.S.](#6-strategic-educational--research-advantages-in-the-us)
- [Comparison between Europe and the USA](#comparison-between-europe-and-the-usa)
  - [1. Tier 1: Entry-Level & University Lab Systems (< $3 Million CapEx)](#1-tier-1-entry-level--university-lab-systems--3-million-capex)
  - [2. Tier 2: Mid-Scale Research & Regional HPC Systems ($8M – $13M CapEx)](#2-tier-2-mid-scale-research--regional-hpc-systems-8m--13m-capex)
  - [3. Tier 3: Flagship Enterprise & National Lab Systems ($14M – $30M+ CapEx)](#3-tier-3-flagship-enterprise--national-lab-systems-14m--30m-capex)
  - [Strategic Summary: U.S. vs. Europe](#strategic-summary-us-vs-europe)
- [Comparison between European and USA Universities](#comparison-between-european-and-usa-universities)
  - [1. European Universities Hosting On-Premise Quantum Computers](#1-european-universities-hosting-on-premise-quantum-computers)
  - [2. U.S. Universities Hosting On-Premise Quantum Computers](#2-us-universities-hosting-on-premise-quantum-computers)
  - [3. Europe vs. USA: Key Structural Differences](#3-europe-vs-usa-key-structural-differences)
- [Specific curriculum and degree structures at these universities](#specific-curriculum-and-degree-structures-at-these-universities)
  - [1. Curriculum & Degree Structures at Hardware-Hosting Universities](#1-curriculum--degree-structures-at-hardware-hosting-universities)
  - [2. How Non-Hosting Universities Gain Dedicated Access: Regional Consortia](#2-how-non-hosting-universities-gain-dedicated-access-regional-consortia)
  - [United States: Regional Innovation Engines & State Coalitions](#united-states-regional-innovation-engines--state-coalitions)
  - [Europe: Centralized Supercomputing Federation](#europe-centralized-supercomputing-federation)
  - [3. Consortia Comparison: U.S. vs. Europe](#3-consortia-comparison-us-vs-europe)
<!-- /inline-toc -->


## Europe

Several European quantum computing companies build and sell functioning quantum hardware—either as on-premise systems or via cloud/hybrid access. [1](https://www.aqt.eu/), [2](https://www.quixquantum.com/), [3](https://raisingeurope.substack.com/p/cartography-5-european-quantum-computing)

- **IQM Quantum Computers (Finland):** Builds superconducting quantum processors and full-stack systems. It sells smaller lab systems (such as the 5-qubit Spark) and larger supercomputing systems (such as the 54-qubit Radiance), alongside cloud access. [1](https://dealroom.co/lists/quantum-computing-startups-europe/), [2](https://www.youtube.com/watch?v=Dhs919hvJts), [3](https://raisingeurope.substack.com/p/cartography-5-european-quantum-computing)
- **[Alpine Quantum Technologies](https://www.aqt.eu/) (Austria):** Develops trapped-ion quantum computers intended for high-performance computing (HPC) data center integration and cloud access, built into rack-mounted systems. [1](https://www.aqt.eu/)
- **PASQAL (France):** Develops neutral-atom quantum processors that can operate in analog and digital modes for on-premise and cloud use. [1](https://dealroom.co/lists/quantum-computing-startups-europe/)
- **[QuiX Quantum](https://www.quixquantum.com/) (Netherlands):** Produces quantum photonic hardware and modular systems, such as Carina, designed for hybrid computing setups. [1](https://www.quixquantum.com/)


**All four companies sell both functioning on-premise quantum hardware and online cloud access** to their systems. [1](https://www.aqt.eu/products/), [2](https://investors.pasqal.com/node/8076/pdf), [3](https://www.eetimes.com/quix-quantum-aims-for-universal-photonic-quantum-computer-in-2026/)

Here is how each company handles physical sales versus cloud services:

|Company|On-Premise Hardware Sales|Online Cloud Services|
|---|---|---|
|**IQM Quantum Computers** (Finland)|**Yes.** Sells full-stack systems for research labs and supercomputing centers, including IQM Spark (5 qubits) and IQM Radiance (20, 54, and 150 qubits).|**Yes.** Offers pay-as-you-go access via its [IQM Resonance](https://resonance.iqm.tech/) platform (such as the 20-qubit Garnet and 54-qubit Emerald/Crystal systems) as well as through AWS Braket.|
|**Alpine Quantum Technologies (AQT)** (Austria)|**Yes.** Sells 19-inch rack-mounted trapped-ion computers (such as the IBEX Q1) designed to fit directly into standard data centers.|**Yes.** Provides direct access through its [AQT ARNICA](https://www.aqt.eu/products/quantum-cloud/) service (with pay-per-circuit/shot or hourly pricing), plus third-party platforms like AWS Braket, Scaleway, and qBraid.|
|**PASQAL** (France)|**Yes.** Sells neutral-atom QPUs (such as the 140+ qubit Orion series) for on-site data center and HPC integration.|**Yes.** Offers remote access via [Pasqal Cloud Services](https://www.pasqal.com/solutions/cloud/), as well as through Google Cloud, Microsoft Azure Quantum, OVHcloud, and Scaleway.|
|**QuiX Quantum** (Netherlands)|**Yes.** Sells photonic quantum processors and modular rack-mounted computers (such as Carina and earlier 8- and 64-mode systems delivered to research centers).|**Yes.** Operates the [Bia™ Quantum](https://www.quixquantum.com/news/bia-launch) Quantum-as-a-Service (QaaS) cloud platform for near-term photonic and hybrid computing workloads.|

### Key Distinction in Hardware Type

While all four sell physical machines, keep in mind that **IQM and AQT sell universal gate-based quantum computers** (capable of running general quantum circuits like Qiskit or Cirq), whereas **PASQAL and QuiX Quantum primarily focus on specialized/analog or near-term photonic architectures** (excelling at quantum simulation, boson sampling, and optimization problems while scaling toward universal fault-tolerant systems). [1](https://www.aqt.eu/aqt-quantum-computer-go-live-on-scaleway-cloud/), [2](https://www.aqt.eu/products/quantum-cloud/), [3](https://docs.olcf.ornl.gov/quantum/quantum_systems/iqm.html), [4](https://digitalinfrastructure.news/news/68521/quix-quantum-launches-bia-quantum-cloud-computing-service), [5](https://investors.pasqal.com/node/8076/pdf)

**All four European quantum systems now support universal gate-based circuits or hybrid execution, though they differ drastically in qubit count, connectivity, and operating environment.**

Here is a side-by-side technical comparison of their flagship commercial systems:

| Specification                  | IQM Quantum Computers (Emerald / Garnet)                                                      | Alpine Quantum Technologies (IBEX Q1)                                                                     | PASQAL (Orion / Fresnel)                                                                                                                          | QuiX Quantum (Carina)                                                                                         |
| ------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Qubit Modality**             | Superconducting (Transmon with tunable couplers)                                              | Trapped-Ion (\(^{40}\text{Ca}^+\) Calcium-40 ions)                                                        | Neutral Atoms (\(^{87}\text{Rb}\) Rubidium-87 in optical tweezers)                                                                                | Photonic (Single photons on silicon nitride chips)                                                            |
| **Qubit Count**                | **20** (Garnet) to **54** (Emerald) on cloud; **150** on-premise                              | **12** qubits                                                                                             | **100** (Orion Beta) to **140–200** (Orion Gamma)                                                                                                 | **4 computational** photonic qubits (8 input modes)                                                           |
| **Runs Gate Circuits?**        | **Yes (Native Gate-Model).** Executes standard digital circuits via Qiskit, Cirq, and CUDA-Q. | **Yes (Native Gate-Model).** Executes digital circuits up to 2,000 gates via Qiskit, Cirq, and PennyLane. | **Dual-Mode (Analog & Digital).** Cloud QPUs primarily run **analog** Hamiltonian evolution via Pulser; architecture also supports digital gates. | **Yes (Measurement-Based / MBQC).** Translates gate-model algorithms into adaptive single-qubit measurements. |
| **Qubit Connectivity**         | Nearest-neighbor (square/crystal lattice)                                                     | **All-to-all** (fully connected register; zero SWAP overhead)                                             | **Reconfigurable 2D/3D** (atoms can be dynamically arranged via optical tweezers)                                                                 | Cluster-state entanglement woven on-chip                                                                      |
| **2-Qubit Gate Fidelity**      | **~99.51%** median (Garnet); ~98% typical on 5-qubit Spark                                    | **~98.7% – 98.85%** average across all pairs                                                              | Analog interaction fidelity (not measured via standard 2Q gate metrics)                                                                           | Measurement-based feed-forward fidelity                                                                       |
| **1-Qubit Gate Fidelity**      | **~99.92%** median                                                                            | **~99.97%** average                                                                                       | High global/local laser addressing fidelity                                                                                                       | High linear-optical phase-shifter precision                                                                   |
| **Speed / Shot Rate**          | Very fast (~20–40 ns 1Q gates; ~60 ns 2Q gates)                                               | ~5.5+ circuits/sec (>20,000 circuits/hour)                                                                | ~0.25 Hz to a few Hz (limited by atom loading/rearrangement)                                                                                      | High optical clock rate (limited by heralded single-photon multiplexing)                                      |
| **Operating Temp & Footprint** | Cryogenic (~10–20 mK dilution refrigerator); lab/HPC hall footprint                           | **Room temperature**; fits in two standard 19-inch server racks (< 2 kW power)                            | **Room temperature** vacuum chamber; modular data-center footprint                                                                                | **Room temperature**; fits in standard 19-inch data center racks                                              |


### Architectural Trade-offs at a Glance

- **Best for Deep, Complex Gate Circuits (Small Scale): AQT IBEX Q1.** Even though it has only 12 qubits, its **all-to-all connectivity** eliminates the need for SWAP gates, giving it a high Quantum Volume (\(128 = 2^7\)) and allowing circuits up to 2,000 gates deep. [1](https://www.aqt.eu/products/ibex-q1/)
- **Best for Fast, Multi-Qubit Digital Circuits: IQM Emerald / Garnet.** Superconducting gates run in nanoseconds, making IQM much faster per shot than ion traps or neutral atoms. IQM also demonstrated full-chip 54-qubit GHZ entanglement on Emerald, proving all 54 qubits can be used together in a single circuit. [1](https://aws.amazon.com/braket/quantum-computers/iqm/), [2](https://www.hpcwire.com/off-the-wire/iqm-reports-full-chip-entanglement-on-54-qubit-quantum-processor/)
- **Best for Large-Scale Analog Simulation & Graph Optimization: PASQAL Orion.** With 100–200 qubits that can be physically arranged into arbitrary 2D geometries, PASQAL excels at native graph problems (like Maximum Independent Set) and quantum many-body simulations without decomposing them into deep gate sequences. [1](https://docs.pasqal.com/qpu-emulators/qpus/), [2](https://www.scaleway.com/en/docs/quantum-computing/additional-content/pasqal-qpus/)
- **Best for Room-Temperature Photonic R&D & MBQC: QuiX Carina.** While earlier QuiX processors were specialized boson samplers, **Carina** is a universal measurement-based quantum computer. Its current 4-computational-qubit size is meant for early algorithm testing and HPC/data-center integration rather than large-scale runs. [1](https://www.forbes.com/sites/johnkoetsier/2026/07/14/heres-the-first-universal-photonic-quantum-computer-you-can-actually-install/)

### Transpilation Overhead and Cloud Execution Costs

**Cloud execution costs range from ~$14.80 per 10,000 shots on IQM superconducting hardware to €3,000/hour on PASQAL neutral-atom processors, while transpilation overhead depends entirely on hardware topology (ranging from 0% SWAP overhead on AQT's all-to-all ion trap to 1.5x–3x+ gate expansion on nearest-neighbor lattices).**

Below is the exact **transpilation overhead formula/multiplier** for each architecture alongside **verified cloud pricing** (using a **10,000-shot single-circuit job** as a concrete baseline).

#### 1. Transpilation Overhead by Architecture

Transpilation overhead consists of two parts: **basis-gate decomposition** (translating standard gates like `CNOT`, `H`, and `RZ` into native hardware pulses) and **routing overhead** (inserting `SWAP` gates when two qubits aren't physically connected).

|System|Native Gate Set|Connectivity & Routing Overhead|Exact Transpilation Impact|
|---|---|---|---|
|**IQM (Garnet / Emerald)**|**PRX** (phased X-rotation) + **CZ** (controlled-Z)|**2D Square/Crystal Lattice** (degree 4 connectivity)|**Low basis overhead, moderate routing overhead.** A standard `CNOT` decomposes into `1 CZ + 2 PRX` gates. However, non-adjacent qubits require `SWAP` chains (`1 SWAP = 3 CZ + 6 PRX`), typically increasing total 2-qubit gate depth by **1.5x to 3x** depending on circuit density.|
|**AQT (IBEX Q1)**|**R** (arbitrary single-qubit rotation) + **RXX** (Mølmer–Sørensen)|**All-to-All** (12-ion linear register)|**Zero routing overhead.** Every qubit connects directly to every other qubit—**0 SWAP gates** are ever needed. Any 2-qubit gate (`CNOT`, `CZ`, `SWAP`) decomposes into **1 native `RXX` gate** plus single-qubit rotations.|
|**PASQAL (Orion / Fresnel)**|**Analog Rydberg Hamiltonian** (or global/local Rydberg pulses)|**Reconfigurable 2D Optical Tweezers**|**Paradigm translation, not gate routing.** Instead of decomposing into `CNOT`s, you map your problem graph directly onto physical atom coordinates (within blockade radius). Standard gate circuits suffer heavy overhead unless compiled into native analog pulse sequences via **Pulser**.|
|**QuiX Quantum (Carina)**|**Measurement-Based (MBQC)** adaptive single-qubit measurements|**On-chip Cluster State** (photonic modes)|**Cluster-state compilation.** Standard gate circuits are converted into a graph state where each gate consumes physical photonic modes and requires feed-forward phase adjustments.|

#### 2. Cloud Execution Costs (Verified Rates & 10,000-Shot Baseline)

Cloud pricing varies by whether you access the QPU via a hyperscaler (AWS Braket, Microsoft Azure Quantum), a European cloud aggregator (Scaleway, OVHcloud), or the vendor's direct portal.

|System|Cloud Access Path|Published Pricing Model|Cost for 10,000 Shots (Baseline)|Free Tier / Credits|
|---|---|---|---|---|
|**IQM Garnet (20Q)**|**AWS Braket**|**$0.30 / task** + **$0.00145 / shot**|**$14.80**|AWS Free Tier (1 hr simulation)|
|**IQM Garnet (20Q)**|**IQM Resonance** (Direct)|**$0.50 / QPU-second** (or $0.30/s on Sirius)|**~$1.00 – $2.50** _(10k shots take ~2–5 sec)_|**$30 / month** free credits|
|**IQM Emerald (54Q)**|**AWS Braket**|**$0.30 / task** + **$0.00160 / shot**|**$16.30**|—|
|**IQM Emerald (54Q)**|**IQM Resonance** / **Scaleway**|**$0.75 / QPU-second** (Resonance); **€3,000 / hr** (Scaleway)|**~$1.50 – $3.75** _(Resonance runtime)_|**$30 / month** (Resonance); **€100** signup (Scaleway)|
|**AQT IBEX Q1 (12Q)**|**AWS Braket**|**$0.30 / task** + **$0.02350 / shot**|**$235.30**|—|
|**AQT IBEX Q1 (12Q)**|**Open Quantum** / **Scaleway**|**$0.18–$0.36 / task** + **$0.0141–$0.0282 / shot**|**~$141.36 – $282.36**|**$25 / 90 days** (Open Quantum); **€100** (Scaleway)|
|**PASQAL Fresnel (100Q)**|**Azure Quantum** / **OVHcloud**|**€3,000 / QPU-hour** (~€0.83/sec)|**N/A (Time-billed)** _(~10k shots at 1–4 Hz takes ~40–160 mins = **€2,000–€8,000**)_|**€100** signup credits on Scaleway|
|**PASQAL Fresnel (100Q)**|**Scaleway**|**€3.30 / shot** + **€0.83 / second**|**€33,000+** _(designed for low-shot analog runs)_|**€100** signup credits|
|**QuiX Carina (4Q)**|**QuiX Bia™ Cloud**|**Custom / Quote-based** (Pilot & QaaS subscriptions)|**Quote-only** (no public pay-as-you-go meter)|Academic/pilot access upon request|

### Key Cost & Performance Takeaways

1. **Direct Vendor Billing vs. AWS Braket (IQM):** Because superconducting gates execute in nanoseconds, **IQM Resonance's per-second billing ($0.50–$0.75/s)** is roughly **5x to 10x cheaper** for high-shot jobs (10,000+ shots) than AWS Braket's flat per-shot fee. [1](https://arxiv.org/html/2607.28572v1), [2](https://zksf.org/blog/quantum-computing-cost-2026/), [3](https://quantumfrontier.substack.com/p/the-cost-of-a-qubit?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack)
2. **Trapped-Ion Shot Premium vs. Circuit Depth (AQT):** AQT IBEX Q1 costs **~15x more per shot** than IQM on AWS Braket ($235.30 vs. $16.30 for 10,000 shots). However, if your circuit has dense all-to-all entanglement (like a SWAP test or QAOA on a complete graph), IQM's `SWAP` overhead may degrade fidelity to noise, whereas AQT executes the circuit with **zero SWAPs**. [1](https://quantumcomputingcost.com/), [2](https://quantumcomputingcost.com/calculator/)
3. **Neutral-Atom Shot Economics (PASQAL):** Neutral-atom traps cycle slowly (loading and rearranging atoms takes hundreds of milliseconds per shot), which is why PASQAL charges by the hour (€3,000/hr) or €3.30/shot. You typically run **100 to 1,000 shots** on PASQAL rather than 10,000. [1](https://quantumfrontier.substack.com/p/the-cost-of-a-qubit?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [2](https://quantumbenchmarkzoo.org/content/business-info/hardware-access)

### On-premise Acquisition Costs
**On-premise acquisition costs range from €240,000 (~$277,000) for an entry-level photonic processor up to €13 million (~$14.8 million) for full-scale neutral-atom and trapped-ion data center systems.**

While vendors typically customize quotes based on site integration and maintenance contracts, recent commercial orders and EuroHPC public procurement disclosures establish clear price benchmarks for each system:

|Company & System|Disclosed / Estimated Acquisition Price|What Is Included & Deployment Notes|
|---|---|---|
|**QuiX Quantum** _(Netherlands)_|**€240,000 – €790,000** (~$277k – $913k) for **Alquor 2.0** processors  <br>**Multi-million euro** (custom quote) for full **Carina** systems|• **Alquor 2.0** list prices: €240k (8-mode), €490k (20-mode), and €790k (32-mode) for air-cooled, rack-mountable photonic processors.  <br>• **Carina** (universal MBQC computer) includes photon generation, switching, integration, and support.|
|**IQM Quantum Computers** _(Finland)_|**< €1 million** (~$1.1M) for **IQM Spark** (5 qubits)  <br>**€5 million** (~$5.7M) for **24-qubit** systems  <br>**€8 million – €10 million** for **IQM Radiance R3** (54 qubits)|• **IQM Spark** includes the full system, dilution refrigerator, control electronics, training, and 1 year of maintenance.  <br>• **Radiance R3 (54Q)** pricing is anchored by IQM's November 2026 commercial sale to QAI Co., Ltd. (upgradable to 150 qubits).|
|**Alpine Quantum Technologies (AQT)** _(Austria)_|**~€12.28 million** (~$14 million) for data-center trapped-ion systems (e.g., PIAST-Q / IBEX class)|• Anchored by EuroHPC's public procurement for the trapped-ion system in Poland.  <br>• Fits into two standard 19-inch racks at room temperature (< 2 kW power), avoiding cryogenic facility retrofits.|
|**PASQAL** _(France)_|**~€13 million** (~$14.8 million) for **Orion / Fresnel** class systems (100–200 qubits)|• Anchored by EuroHPC's procurement for CINECA's neutral-atom system in Italy.  <br>• Operates at room temperature inside a vacuum chamber, requiring vibration isolation and optical-table environmental controls.|

### Ongoing Total Cost of Ownership (TCO) Considerations

Beyond the upfront hardware purchase price, on-premise buyers should budget for **10% to 20% annually** in operational overhead:
- **Maintenance & Calibration Contracts:** Typically bundled for the first year, with annual service agreements required afterward for laser realignment (AQT/PASQAL) or microwave/cryogenic servicing (IQM).
- **Facility & Power Infrastructure:** Superconducting systems (IQM) require continuous power (~10–25 kW) and liquid helium/cryogenic cooling support, whereas trapped-ion (AQT) and photonic (QuiX) rack systems plug into standard data-center power and air cooling. [1](https://www.aqt.eu/products/ibex-q1/), [2](https://www.datacenterdynamics.com/en/news/quix-quantum-announces-commercial-availability-of-alquor-20-quantum-photonic-processor-platform/)
- **Specialized Staff:** Operating an on-premise QPU generally requires 1–3 dedicated quantum engineers or cryogenics/optics technicians unless covered by a vendor-managed on-site service contract.

### Financial Break-even over a 5-year hardware Lifecycle

**To reach financial break-even over a standard 5-year hardware lifecycle (including 15% annual maintenance and staffing overhead), you need between ~11,400 experiments on a neutral-atom system and over 1.1 million experiments on a 54-qubit superconducting system** —assuming a 10,000-shot single-circuit workload.

Because cloud providers price superconducting shots cheaply while charging steep premiums for slower trapped-ion and neutral-atom shots, the financial justification depends heavily on your qubit modality and daily throughput.

#### 1. Financial Break-Even Analysis (5-Year Lifecycle)

The calculations below compare **5-Year Total Cost of Ownership (TCO)**—calculated as `Upfront CapEx + (5 years × 15% annual OpEx)`—against the cost of running **10,000-shot single circuits** on commercial cloud platforms (converted at `€1 = $1.155`):

|System|Est. Upfront CapEx|5-Year TCO _(CapEx + 75% OpEx)_|Cloud Cost per 10k-Shot Job|Break-Even Experiments _(5-Yr Total)_|Required Pace to Justify Purchase|
|---|---|---|---|---|---|
|**IQM Spark (5Q)**|**$1,039,500** _(€900k)_|**$1,819,125**|**$14.80** _(AWS Braket)_|**122,914**|**67 jobs/day** _(24,583/yr)_|
|**IQM Radiance (54Q)**|**$10,395,000** _(€9M)_|**$18,191,250**|**$16.30** _(AWS Braket)_  <br>**$2.50** _(IQM Resonance)_|**1,116,028** _(vs. Braket)_  <br>**7,276,500** _(vs. Direct)_|**612 jobs/day** _(vs. Braket)_  <br>**3,987 jobs/day** _(vs. Direct)_|
|**AQT IBEX Q1 (12Q)**|**$14,183,400** _(€12.28M)_|**$24,820,950**|**$235.30** _(AWS Braket)_|**105,486**|**58 jobs/day** _(21,097/yr)_|
|**PASQAL Orion (100Q+)**|**$15,015,000** _(€13M)_|**$26,276,250**|**~$2,310** _(€2,000 @ ~40 min)_|**11,375**|**6.2 jobs/day** _(2,275/yr)_|

_(Note: **QuiX Quantum Carina** is excluded from the break-even table because its cloud service uses custom pilot subscriptions rather than a public per-shot rate, though its lower entry hardware price—starting at €240k for Alquor processors—lowers the CapEx threshold significantly.)_

![Five-year ownership break-even analysis]({{ '/assets/img/5-year_ownership_break_even.png' | relative_url }})

#### 2. Time & Volume Realities: When Does Buying Make Sense?

- **Superconducting Systems (IQM) Require Massive Batch Workloads:**
    - Because superconducting gates run in nanoseconds, cloud execution is inexpensive. To justify a **$10.4M** 54-qubit Radiance system against AWS Braket pricing, you must run **~612 circuits every single day for 5 years**—typical of variational quantum eigensolvers (VQE), quantum machine learning training loops, or multi-department HPC centers running continuous batch queues.
    - For a single research lab, **IQM Spark (5Q)** is the practical entry point: running ~67 jobs/day (easily achievable in under 10 minutes of QPU time) pays back the **$1.04M** system within 5 years.
- **Trapped-Ion & Neutral-Atom Systems Break Even on High-Value Research:**
    - Because cloud shots on **AQT IBEX Q1** cost $235.30 per 10k shots, running just **58 jobs per day** (roughly 3 hours of daily runtime at ~5.5 circuits/sec) achieves full ROI in 5 years.
    - On **PASQAL**, 10,000 shots takes ~40+ minutes at 4 Hz. Running **~6 such experiments per day** (~4 hours of daily QPU time) justifies owning the **$15M** system over renting cloud hours.

#### 3. Non-Financial Advantages: Education & Research Output

Most universities, national labs, and HPC centers do not buy quantum computers purely for per-shot dollar savings—they acquire them for capabilities that cloud APIs strictly block:

##### Research Output Advantages
- **Pulse-Level & Low-Level Hardware Access:** Cloud platforms restrict users to high-level gate abstractions (`Qiskit`/`Cirq`) to protect multi-tenant hardware. On-premise ownership grants direct access to **microwave pulse shaping (IQM)**, **laser addressing parameters (AQT/PASQAL)**, and **optical phase-shifter voltages (QuiX)**—enabling original research in **quantum error mitigation, optimal control, and novel native gate design**.
- **Zero Queue Latency for Hybrid Algorithms:** Variational algorithms (VQE, QAOA) and quantum-classical neural networks require thousands of tight classical-quantum feedback loops. Cloud queues introduce seconds-to-minutes of latency per iteration; an on-premise QPU integrated directly with a local GPU cluster reduces loop latency to **milliseconds**, making iterative training practical.
- **Custom Calibration & Hardware Co-Design:** Researchers can intentionally introduce controlled noise, test non-standard qubit encodings (such as qudits on trapped ions), or integrate custom cryogenics/optics peripherals—experiments impossible on shared cloud backends.
- **Data Sovereignty & IP Protection:** Proprietary molecular structures, defense algorithms, or sensitive healthcare datasets never leave your local network.

##### Educational & Workforce Advantages
- **Full-Stack Hardware Training:** Cloud access only teaches software circuit programming. On-premise systems train graduate students and engineers in **cryogenics, RF/microwave engineering, ultra-high vacuum systems, laser stabilization, and FPGA control electronics**—the exact skills most sought after by quantum hardware employers.
- **Unmetered Student Experimentation:** In university courses, unpredictable cloud overages force instructors to cap student shot counts. Local ownership gives entire cohorts unlimited, zero-marginal-cost access for capstone projects and hackathons.
- **Grant Competitiveness & Institutional Prestige:** Housing physical quantum hardware acts as an anchor asset for multi-institutional grants (e.g., NSF, DOE, or Horizon Europe funding) and attracts top faculty and industry partnerships.


## USA

**In the United States, five major quantum computing vendors—IBM, Rigetti Computing, IonQ, Quantinuum, and QuEra Computing—offer both functioning on-premise quantum hardware and online cloud access.** [1](https://www.quantinuum.com/blog/introducing-helios-the-most-accurate-quantum-computer-in-the-world), [2](https://www.linkedin.com/pulse/top-10-quantum-computing-companies-em360-wf9rf), [3](https://quantumcomputingcost.com/ibm-quantum-system-two-price/), [4](https://quip.network/blog/quantum-computer-price), [5](https://qollab.xyz/explore/buy-a-quantum-computer), [6](https://www.quera.com/blog-posts/the-billion-dollar-opportunity-of-on-premise-quantum-computing)

Below is the complete end-to-end breakdown for U.S. systems—covering commercial availability, hardware specifications, transpilation overhead, cloud pricing, on-premise acquisition costs, and a 5-year ownership ROI analysis.


### 1. U.S. Vendors: On-Premise Sales vs. Online Cloud Services

While tech giants like Google build superconducting chips (e.g., Willow) primarily for internal research, the five commercial U.S. hardware providers below actively sell physical systems to universities, national labs, and data centers alongside public cloud access: [1](https://quantumcomputingcost.com/ibm-quantum-system-two-price/), [2](https://quantumfrontier.substack.com/p/the-cost-of-a-qubit?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [3](https://www.linkedin.com/pulse/top-10-quantum-computing-companies-em360-wf9rf), [4](https://quip.network/blog/quantum-computer-price), [5](https://qollab.xyz/explore/buy-a-quantum-computer), [6](https://www.quera.com/blog-posts/the-billion-dollar-opportunity-of-on-premise-quantum-computing), [7](https://www.quantinuum.com/blog/introducing-helios-the-most-accurate-quantum-computer-in-the-world)

| Company (HQ)                                                                                           | Modality           | On-Premise Hardware Sales                                                                                                                                                       | Online Cloud Services                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------ | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[IBM Quantum](https://www.ibm.com/quantum/products)** _(New York)_                                   | Superconducting    | **Yes.** Sells full-stack **IBM Quantum System One** and modular **System Two** installations (housing 133- to 156-qubit Heron processors) via enterprise/government contracts. | **Yes.** Direct access via [IBM Quantum Platform](https://quantum.cloud.ibm.com/computers?type=Heron) (Open, Pay-As-You-Go, Flex, and Premium plans).               |
| **[Rigetti Computing](https://qcs.rigetti.com/qpus)** _(California)_                                   | Superconducting    | **Yes.** Sells the 9-qubit **Novera** QPU (bare chip or turnkey system) and full-scale **Cepheus-1-108Q** systems to research labs and governments.                             | **Yes.** Available on **Rigetti Quantum Cloud Services (QCS)**, [Amazon Braket](https://aws.amazon.com/braket/pricing/), Microsoft Azure Quantum, and Open Quantum. |
| **[IonQ](https://www.ionq.com/quantum-systems/forte-enterprise)** _(Maryland)_                         | Trapped-Ion        | **Yes.** Sells data-center-ready, rack-mounted **IonQ Forte Enterprise** (36 qubits) systems for on-site HPC integration.                                                       | **Yes.** Available via **IonQ Quantum Cloud**, Amazon Braket, Azure Quantum, and Google Cloud Marketplace.                                                          |
| **[Quantinuum](https://www.quantinuum.com/products-solutions/quantinuum-systems/helios)** _(Colorado)_ | Trapped-Ion (QCCD) | **Yes.** Offers on-premise deployments of its **H-Series** and 98-qubit **Helios** systems (with optional NVIDIA GB200 integration).                                            | **Yes.** Direct cloud access and **Azure Quantum** enterprise subscriptions.                                                                                        |
| **[QuEra Computing](https://www.quera.com/aquila)** _(Massachusetts)_                                  | Neutral Atoms      | **Yes.** Sells on-premise **Aquila** (256-qubit analog) and **Gemini** (260-qubit digital/QEC testbed) systems for HPC facilities.                                              | **Yes.** Public pay-per-shot access on **Amazon Braket** (Aquila) and enterprise cloud access (Gemini).                                                             |


### 2. Technical Specifications Comparison

|Specification|IBM (Heron r2 / r3)|Rigetti (Cepheus-1-108Q)|IonQ (Forte Enterprise)|Quantinuum (Helios)|QuEra (Aquila / Gemini)|
|---|---|---|---|---|---|
|**Qubit Type**|Superconducting (Fixed-frequency transmon + tunable couplers)|Superconducting (Multi-chip 3×4 array of 9Q chiplets)|Trapped-Ion (¹⁷¹Yb⁺ Ytterbium ions)|Trapped-Ion (QCCD shuttling ion traps)|Neutral Atoms (⁸⁷Rb Rubidium in optical tweezers)|
|**Qubit Count**|**156** programmable qubits|**108** physical qubits|**36** algorithmic/physical qubits|**98** fully connected physical qubits|**256** (Aquila) to **260** (Gemini)|
|**Runs Digital Circuits?**|**Yes (Native Gate-Model)** via Qiskit.|**Yes (Native Gate-Model)** via Quil, Qiskit, Cirq.|**Yes (Native Gate-Model)** via Qiskit, Cirq, PennyLane.|**Yes (Native Gate-Model)** via TKET, Guppy, Qiskit.|**Aquila:** Analog Hamiltonian.  <br>**Gemini:** **Yes (Digital Gate-Mode)** + QEC.|
|**Connectivity**|**Heavy-Hex Lattice** (degree 2–3 nearest-neighbor)|**2D Square Lattice** (degree 4 nearest-neighbor)|**All-to-All** (36-ion chain; zero SWAP overhead)|**All-to-All** (via physical ion shuttling)|**Reconfigurable 2D** (Aquila) / **All-to-All** shuttling (Gemini)|
|**2-Qubit Gate Fidelity**|**~99.7% – 99.93%** (`CZ` gate; best 2Q error 6.3× 10⁻⁴)|**~99.1%** median (`CZ` gate)|**~99.6%** average (`ZZ` / Mølmer–Sørensen)|**99.921%** across all qubit pairs (industry-leading)|**~99.5%** global 2-qubit gate fidelity (Gemini)|
|**1-Qubit Gate Fidelity**|**~99.98%**|**~99.9%**|**~99.95% – 99.98%**|**99.9975%**|**99.7% – 99.9%**|
|**Gate Speed / Rep Rate**|**~68 ns** 2Q gate; 330k–340k CLOPS|**Nanosecond** gates; ~25–30 µs coherence|**~135 µs** (1Q) / **~600 µs** (2Q)|Millisecond-scale (includes ion transport)|**~1 – 4 shots/second** (atom loading cycle)|
|**Footprint & Cooling**|Dilution refrigerator (~10 mK); large room/cryo plant|Dilution refrigerator (~10 mK); lab/data center bay|**Room temperature**; standard 19-inch server racks|Cryogenic ion trap (~10–20 K) + optical rack|**Room temperature** vacuum chamber (< 12 kW, ~500–600 sq ft)|


### 3. Exact Transpilation Overhead & Cloud Execution Costs

#### Transpilation Overhead by Architecture

- **IBM Heron (Heavy-Hex Lattice):** Native gates are `CZ, ID, RZ, SX, X`. Because heavy-hex has sparse connectivity (each qubit connects to only 2 or 3 neighbors), non-local circuits require heavy `SWAP` routing (`1 SWAP = 3 CZ`), typically inflating 2-qubit gate counts by **2.0x to 3.5x** on dense circuits. [[1](https://arxiv.org/html/2410.00916v1)]
- **Rigetti Cepheus-1 (Square Lattice):** Native gates are `CZ` and single-qubit `RX`/`RZ` rotations. Its 4-neighbor square lattice reduces `SWAP` chains slightly compared to heavy-hex, resulting in a **1.5x to 2.5x** 2-qubit gate multiplier. [[1](https://qcs.rigetti.com/qpus)]
- **IonQ Forte & Quantinuum Helios (All-to-All):** Native 2-qubit gates (`ZZ` / `RXX`) execute directly between **any pair of qubits**. **Routing overhead is 0% (0 SWAP gates)**—ideal for deep, densely entangled circuits. [[1](https://www.quantinuum.com/blog/introducing-helios-the-most-accurate-quantum-computer-in-the-world)]
- **QuEra Aquila / Gemini:** Aquila compiles problems into spatial atom coordinates and global Rydberg laser pulses (via `Bloqade`), avoiding digital gate decomposition entirely. Gemini supports QASM digital circuits with physical atom shuttling between storage and entanglement zones. [[1](https://www.quera.com/gemini), [2](https://www.quera.com/aquila)]

#### Verified Cloud Execution Costs (10,000-Shot Single-Circuit Baseline)

|System|Cloud Platform|Published Pricing Formula|Cost for 10,000 Shots|Free Tier / Credits|
|---|---|---|---|---|
|**Rigetti Cepheus-1 (108Q)**|**AWS Braket**|**$0.30 / task** + **$0.000425 / shot**|**$4.55**|**$50** free on Open Quantum|
|**IBM Heron r2/r3 (156Q)**|**IBM Quantum**|**$1.60 / QPU-sec** ($96/min Pay-As-You-Go; $72/min Flex)|**~$8.00** _(~5 sec runtime for 10k shots)_|**10 mins/month** free (Open Plan)|
|**QuEra Aquila (256Q)**|**AWS Braket**|**$0.30 / task** + **$0.01000 / shot**|**$100.30** _(typically run at 100–1,000 shots = $1.30–$10.30)_|AWS Free Tier (simulators)|
|**IonQ Forte Enterprise (36Q)**|**AWS Braket**|**$0.30 / task** + **$0.08000 / shot** _(2,500-shot min with error mitigation)_|**$800.30** _(or $7,000/hr Braket Direct)_|—|
|**IonQ Forte Enterprise (36Q)**|**Azure Quantum**|**$168.20 min** + **$0.0001645/1Q-shot** + **$0.001121/2Q-shot** (or $25k/mo plan)|**$168.20 – $1,000+** _(scales with gate count)_|**$500** Azure Quantum credits|
|**Quantinuum Helios (98Q)**|**Quantinuum / Azure**|**Enterprise Subscription** starting at **$125,000 / month** (pay-as-you-go via quote)|**Subscription-based**|Academic/research grants|


#### 4. On-Premise Acquisition Costs (CapEx)

U.S. vendors price on-premise systems via negotiated contracts, but SEC filings, university procurement records, and vendor disclosures provide concrete pricing tiers:

|Company & System|Disclosed / Estimated Acquisition Price|Deployment & Facility Details|
|---|---|---|
|**Rigetti Computing**|**~$2.85 million** (turnkey **9Q Novera** system; $900k bare QPU chip only)  <br>**~$8.4 million** (**108Q Cepheus-1** system)|• Turnkey Novera pricing reflects Rigetti's Sept 2025 purchase orders ($5.7M for two systems); 108Q pricing reflects Rigetti's Jan 2026 8-K filing.  <br>• Requires dilution refrigerator, helium/power infrastructure, and RF control racks.|
|**QuEra Computing**|**~$12.5 million** median full system (ranging from **$0.5M** QPU-only to **$10M–$20M+** installed)|• Room-temperature neutral-atom vacuum system (< 12 kW power, ~500–600 sq ft footprint), avoiding cryogenic plant costs.|
|**IBM Quantum**|**$10 million – $30 million+** (custom enterprise/government contract for **System One / System Two**)|• Includes 133–156Q Heron processor(s), cryogenic dilution system, control electronics, and IBM maintenance.|
|**IonQ**|**$10 million – $20 million+** (custom enterprise contract for **Forte Enterprise**)|• Standard 19-inch data center racks operating at room temperature; drops directly into existing HPC server halls.|
|**Quantinuum**|**$15 million – $30 million+** (custom enterprise/national lab contract for **H2 / Helios**)|• Cryogenic trapped-ion chamber with laser tables and optional integrated NVIDIA GB200 classical compute.|

_(Note: Budget an additional **15% per year** of the purchase price for vendor maintenance contracts, laser/cryogenic consumables, and specialized quantum engineering staff.)_


#### 5. 5-Year Ownership ROI & Break-Even Analysis

Assuming a standard **5-year hardware lifecycle** and **15% annual OpEx** (`5-Year TCO = CapEx × 1.75`), here is how many **10,000-shot single-circuit experiments** are required to break even against public U.S. cloud rates:

|System|Est. Upfront CapEx|5-Year TCO _(CapEx + 75% OpEx)_|Cloud Cost per 10k-Shot Job|Break-Even Experiments _(5-Yr Total)_|Required Pace to Justify Purchase|
|---|---|---|---|---|---|
|**Rigetti Novera (9Q)**|**$2,850,000**|**$4,987,500**|**$4.55** _(AWS Braket)_|**1,096,154**|**601 jobs/day** _(219,231/yr)_|
|**Rigetti Cepheus (108Q)**|**$8,400,000**|**$14,700,000**|**$4.55** _(AWS Braket)_|**3,230,769**|**1,770 jobs/day** _(646,154/yr)_|
|**IBM System One/Two (156Q)**|**$15,000,000** _(est.)_|**$26,250,000**|**~$8.00** _(IBM Pay-As-You-Go)_|**3,281,250**|**1,798 jobs/day** _(656,250/yr)_|
|**QuEra Aquila / Gemini (256Q)**|**$12,500,000**|**$21,875,000**|**$100.30** _(AWS Braket)_|**218,096**|**120 jobs/day** _(43,619/yr)_|
|**IonQ Forte Enterprise (36Q)**|**$15,000,000** _(est.)_|**$26,250,000**|**$800.30** _(AWS Braket)_|**32,800**|**18 jobs/day** _(6,560/yr)_|

### Key Takeaways for U.S. Buyers

1. **Superconducting Systems (IBM & Rigetti) Rarely Break Even on Per-Shot Math Alone:** Because AWS Braket charges just **$4.55** for 10,000 shots on Rigetti's 108-qubit Cepheus (and IBM charges ~$8 for 5 seconds of Heron runtime), you would need to run **~1,770 to 1,800 experiments every single day for 5 years** to beat cloud pay-as-you-go pricing. Organizations buy IBM or Rigetti on-premise systems when they need **dedicated 24/7 capacity for a large consortium** (e.g., Cleveland Clinic or Rensselaer Polytechnic Institute) or low-level pulse access. [1](https://quantumcomputingcost.com/aws-braket-pricing/), [2](https://quantumfrontier.substack.com/p/the-cost-of-a-qubit?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [3](https://quip.network/blog/quantum-computer-price), [4](https://firgun.vc/insights/quantum-computer-access-cost)
2. **Trapped-Ion Systems (IonQ & Quantinuum) Break Even Fast:** Because IonQ charges **$800.30 per 10,000 shots** on AWS Braket (and Quantinuum starts at $125,000/month), running just **18 full 10k-shot experiments per day** (~6,560/year) on an on-premise **IonQ Forte Enterprise** achieves full financial ROI within 5 years. [1](https://quantumfrontier.substack.com/p/the-cost-of-a-qubit?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [2](https://quantumcomputingcost.com/ionq-pricing/)
3. **Neutral-Atom Systems (QuEra) Sit in the Middle:** Running **~120 jobs/day** (or ~3.3 hours of continuous daily QPU runtime at 1 Hz) pays back a **$12.5M** QuEra installation in 5 years. [1](https://www.quera.com/blog-posts/the-billion-dollar-opportunity-of-on-premise-quantum-computing), [2](https://www.quera.com/gemini)
### 6. Strategic, Educational & Research Advantages in the U.S.

For U.S. universities, national laboratories (DOE/DOD), and enterprise R&D centers, the primary drivers for on-premise acquisition go beyond shot economics:
- **Federal Grant Competitiveness (NSF, DOE, DARPA, AFRL):** Hosting physical quantum hardware significantly strengthens proposals for major U.S. federal initiatives—such as **NSF Quantum Leap Challenge Institutes (QLCIs)**, **DOE National Quantum Information Science Research Centers**, and **DARPA Quantum Benchmarking** programs.
- **Pulse-Level & Hardware-Software Co-Design:** Public cloud APIs restrict users to compiled gate circuits. Owning a **Rigetti Novera** or **QuEra** system lets researchers directly manipulate microwave waveforms, laser pulses, and FPGA readout electronics to invent new quantum error correction (QEC) codes and error mitigation techniques.
- **Zero-Latency Tightly Coupled HPC:** Hybrid algorithms (VQE, QAOA, quantum machine learning) stall when waiting in multi-tenant cloud queues. Co-locating an IonQ, IBM, or QuEra QPU directly next to an on-premise NVIDIA GPU supercomputer cuts classical-quantum communication latency from minutes to milliseconds.
- **Workforce Development & ITAR/Export Control Compliance:** On-premise systems train U.S. students in high-demand hardware skills (cryogenics, ultra-high vacuum, photonics, RF engineering) while keeping sensitive defense, aerospace, or pharmaceutical workloads completely air-gapped inside secure U.S. facilities. [1](https://q-ctrl.com/blog/combine-boulder-opal-with-queras-aquila-qpu-to-enhance-analog-and-digital-quantum-computing-performance), [2](https://quip.network/blog/quantum-computer-price), [3](https://firgun.vc/insights/quantum-computer-access-cost), [4](https://zksf.org/blog/quantum-computing-cost-2026/)


## Comparison between Europe and the USA

**Across equivalent capital budget tiers, European systems generally offer lower entry-level hardware costs for university labs, whereas U.S. systems deliver higher qubit counts, tighter HPC integration, and faster commercial break-even on trapped-ion machines.**

Below is a direct head-to-head comparison of U.S. and European quantum systems grouped by acquisition budget tier, using a **5-year ownership lifecycle** (`CapEx + 75% OpEx`) and a **10,000-shot single-circuit workload** baseline.


### 1. Tier 1: Entry-Level & University Lab Systems (< $3 Million CapEx)

This tier serves university teaching labs, quantum engineering workforce programs, and small research groups focused on pulse-level control and hardware R&D.

|Metric|QuiX Alquor 2.0 _(Europe)_|IQM Spark _(Europe)_|Rigetti Novera _(USA)_|
|---|---|---|---|
|**Modality & Scale**|Photonic (8–32 optical modes)|Superconducting (5 qubits)|Superconducting (9 qubits)|
|**Upfront CapEx**|**$0.28M – $0.91M** _(€240k–€790k)_|**~$1.04M** _(€900k)_|**~$2.85M** _(turnkey)_ / $900k _(QPU only)_|
|**5-Year TCO**|**~$0.98M** _(mid-tier)_|**$1.82M**|**$4.99M**|
|**Cloud Rate (10k Shots)**|Custom pilot subscription|**$14.80** _(AWS Braket)_|**$4.55** _(AWS Braket)_|
|**5-Year Break-Even**|N/A|**122,973 jobs** _(67.4/day)_|**1,096,154 jobs** _(600.6/day)_|
|**Facility Requirement**|Standard air-cooled server rack|Dilution refrigerator (~10 mK)|Dilution refrigerator (~10 mK)|

- **Winner in Tier 1:** **IQM Spark** is the most cost-effective turnkey gate-model system for universities. At roughly one-third the turnkey price of Rigetti Novera, it breaks even at a realistic **~67 experiments per day** while providing full cryogenic and microwave control training.


### 2. Tier 2: Mid-Scale Research & Regional HPC Systems ($8M – $13M CapEx)

This tier targets regional supercomputing centers and multi-department institutes needing 50 to 250+ qubits for algorithm benchmarking, quantum simulation, and error correction research.

|Metric|Rigetti Cepheus-1 _(USA)_|IQM Radiance R3 _(Europe)_|QuEra Aquila / Gemini _(USA)_|
|---|---|---|---|
|**Modality & Scale**|Superconducting (108 qubits)|Superconducting (54 qubits)|Neutral Atom (256–260 qubits)|
|**Upfront CapEx**|**~$8.40M**|**~$10.40M** _(€9M)_|**~$12.50M** _(median)_|
|**5-Year TCO**|**$14.70M**|**$18.20M**|**$21.88M**|
|**Cloud Rate (10k Shots)**|**$4.55** _(AWS Braket)_|**$16.30** _(Braket)_ / $2.50 _(Direct)_|**$100.30** _(AWS Braket)_|
|**5-Year Break-Even**|**3,230,769 jobs** _(1,770/day)_|**1,116,564 jobs** _(612/day vs. Braket)_|**218,096 jobs** _(120/day)_|
|**Key Technical Edge**|Multi-chip modular scaling|High connectivity + fast shots|Large qubit count + room-temp vacuum|

- **Winner in Tier 2:** **QuEra (USA)** offers the best balance of scale and financial ROI in this tier—delivering **256+ qubits** without dilution refrigerators and breaking even at **120 jobs/day** (~3.3 hours of daily runtime). For pure digital gate speed, **Rigetti Cepheus-1** delivers twice the qubits of IQM Radiance for $2M less CapEx.


### 3. Tier 3: Flagship Enterprise & National Lab Systems ($14M – $30M+ CapEx)

This tier is built for national laboratories, defense contractors, and flagship enterprise HPC data centers prioritizing maximum fidelity, all-to-all connectivity, or fault-tolerant roadmaps.

|Metric|AQT IBEX Q1 _(Europe)_|PASQAL Orion _(Europe)_|IBM System One/Two _(USA)_|IonQ Forte Ent. _(USA)_|Quantinuum Helios _(USA)_|
|---|---|---|---|---|---|
|**Modality & Scale**|Trapped-Ion (12Q)|Neutral Atom (100–200Q)|Superconducting (156Q)|Trapped-Ion (36Q)|Trapped-Ion QCCD (98Q)|
|**Upfront CapEx**|**~$14.18M** _(€12.28M)_|**~$15.02M** _(€13M)_|**$15M – $30M+**|**~$15M – $20M+**|**$15M – $30M+**|
|**5-Year TCO**|**$24.81M**|**$26.29M**|**$26.25M** _(at $15M)_|**$26.25M** _(at $15M)_|**$26.25M+**|
|**Cloud Rate (10k Shots)**|**$235.30** _(Braket)_|**~$2,310** _(€2,000/hr)_|**~$8.00** _(Pay-As-You-Go)_|**$800.30** _(Braket)_|**$125k+/mo** _(Sub)_|
|**5-Year Break-Even**|**105,461 jobs** _(57.8/day)_|**11,379 jobs** _(6.2/day)_|**3,281,250 jobs** _(1,798/day)_|**32,800 jobs** _(18.0/day)_|~17.5 months of sub|
|**Key Technical Edge**|Standard 19" data center rack|Analog + digital graph mapping|Highest superconducting fidelity & speed|36 all-to-all qubits in 19" racks|**99.92% 2Q fidelity** + NVIDIA GB200|

- **Winner in Tier 3:**
    
    - **For High-Fidelity Gate Circuits & Fast ROI:** **IonQ Forte Enterprise (USA)** beats Europe's AQT IBEX Q1 on both scale (36 vs. 12 all-to-all qubits) and financial payback (**18 jobs/day** vs. 57.8 jobs/day) while keeping the same room-temperature 19-inch data center rack footprint.
    - **For Analog Simulation & Low Daily Run Volume:** **PASQAL Orion (Europe)** breaks even at just **6.2 experiments per day**, making it the easiest flagship machine to justify financially when running heavy optimization or Hamiltonian simulations.
    


### Strategic Summary: U.S. vs. Europe

1. **Supply Chain & Export Controls:** If you are deploying inside the United States, **U.S. systems (IBM, Rigetti, IonQ, Quantinuum, QuEra)** simplify ITAR/EAR compliance, federal grant eligibility (NSF, DOE, DOD), and domestic field-engineer response times. Conversely, European institutions benefit from EuroHPC co-funding and regional sovereignty when procuring **IQM, AQT, PASQAL, or QuiX**.
2. **Modality Economics:** Across both regions, **superconducting systems** have the lowest cloud shot costs ($4.55–$16.30 per 10k shots), meaning on-premise ownership only makes financial sense for high-throughput, 24/7 multi-user facilities. **Trapped-ion and neutral-atom systems** carry steep cloud shot/hour premiums, allowing dedicated research centers to achieve full CapEx payback with moderate daily usage (6 to 120 experiments/day).


## Comparison between European and USA Universities

**Europe has roughly twice as many universities hosting on-campus commercial quantum computers as the United States—driven by European Union public procurement and affordable educational systems like the IQM Spark—whereas U.S. university installations are fewer in number but feature larger, flagship enterprise hardware.**

Note that hundreds of universities worldwide build experimental lab qubits or access quantum computers via the cloud. The comparison below covers **universities that physically host full-stack, commercial, or shared HPC-integrated quantum computers on campus**.


### 1. European Universities Hosting On-Premise Quantum Computers

European universities lead globally in campus-hosted commercial hardware, largely due to **IQM Spark** (a $1M educational/research system) and **EuroHPC Joint Undertaking** co-funding that integrates quantum processors directly into university supercomputing centers.

|University|Country|System & Vendor|Modality & Scale|Status & Primary Purpose|
|---|---|---|---|---|
|**Aalto University**|Finland|**IQM** (20-qubit QPU)|Superconducting (20Q)|Operational (2026); quantum engineering education & research.|
|**Politecnico di Torino**|Italy|**IQM Spark** (_Lagrange_)|Superconducting (5Q)|Operational (2025); teaching, student labs, & QCS-Lab research.|
|**Wrocław University of Science & Tech**|Poland|**IQM Spark**|Superconducting (5Q)|Operational (2025); Poland's first superconducting system for students/faculty.|
|**Universidad Politécnica de Madrid (UPM)**|Spain|**IQM Spark** (via Telefónica)|Superconducting (5Q)|Deploying end of 2026; regional hub for Madrid universities & hospitals.|
|**Aalborg University (AAU)**|Denmark|**ConScience / Superconducting QPU**|Superconducting|Ordered Nov 2026 (operational 2027); dedicated engineering student training.|
|**Poznań Univ. of Technology / PSNC**|Poland|**AQT** (_PIAST-Q_)|Trapped-Ion (12Q+)|Operational (2025/2026); EuroHPC hybrid quantum-HPC integration.|
|**VSB – Technical Univ. of Ostrava**|Czechia|**IQM** (_VLQ_ / LUMI-Q)|Superconducting (24Q+)|Operational (2025/2026); EuroHPC consortium system linked to Karolina supercomputer.|
|**University of Stuttgart / HLRS**|Germany|**IQM / Multiple** (QuantumBW)|Superconducting / Photonic|Operational/expanding; integrated with High-Performance Computing Center Stuttgart.|
|**Technical Univ. of Munich (TUM) / LRZ**|Germany|**IQM** (_Euro-Q-Exa_ & Q-Exa)|Superconducting (20Q–54Q)|Operational (2025/2026); hosted at Leibniz Supercomputing Centre (LRZ).|
|**University of Innsbruck**|Austria|**AQT** (Alpine Quantum Tech)|Trapped-Ion (12Q–24Q)|Operational; co-located with AQT & IQOQI for trapped-ion hardware/algorithm research.|
|**University of Strasbourg**|France|**Neutral Atom** (_aQCess_)|Neutral Atoms|Operational; public atomic quantum computing platform with KIT.|
|**Gheorghe Asachi Technical Univ. of Iași**|Romania|**IBM Quantum System One** (planned)|Superconducting|Announced regional hub for Eastern Europe.|

_(Note: Several other major European universities—such as **TU Delft (QuTech)**, **ETH Zurich**, **Chalmers University of Technology**, and **University of Oxford**—operate world-leading, home-built or spinout quantum computers on campus rather than third-party turnkey purchases.)_ [1](https://automatski.com/blog/quantum-computing-clusters-in-europe.html), [2](https://www.quora.com/Which-universities-lead-in-Quantum-Computing-Research)


### 2. U.S. Universities Hosting On-Premise Quantum Computers

In the United States, university-hosted commercial systems are much rarer because U.S. vendors prioritize cloud delivery and multi-million-dollar enterprise/national lab contracts (such as Oak Ridge, Argonne, and Sandia). Only a handful of U.S. campuses host commercial hardware:

|University|State|System & Vendor|Modality & Scale|Status & Primary Purpose|
|---|---|---|---|---|
|**Rensselaer Polytechnic Institute (RPI)**|New York|**IBM Quantum System One**|Superconducting (127Q Eagle)|**Operational (since April 2024);** first university in the world to host an IBM Quantum System One on campus.|
|**University of Chicago**|Illinois|**IBM Quantum System Two** & **IonQ**|Superconducting (Nighthawk r2) + Trapped-Ion|**IBM System Two unveiled Nov 2026** at Hyde Park Labs; **IonQ** dedicated system & quantum network signed Nov 2025.|
|**Florida Atlantic University (FAU)**|Florida|**D-Wave Advantage2**|Quantum Annealing (4,400+ qubits)|**Contracted Jan 2026** for Boca Raton campus installation; logistics, AI, & student training.|
|**Florida International University (FIU)**|Florida|**IonQ Superion 256**|Trapped-Ion (256 physical qubits)|**Contracted Sept 2026** (installing late 2027); dedicated Miami campus data center for R1 research & workforce.|
|**University of Maryland (College Park)**|Maryland|**IonQ / JQI Research Systems**|Trapped-Ion|Hosts experimental trapped-ion machines at the Joint Quantum Institute alongside IonQ's campus HQ.|

_(Note: Major U.S. research universities like **MIT**, **Harvard**, **Caltech**, **UC Berkeley**, **Yale**, and **CU Boulder** operate advanced custom-built academic quantum processors in physics labs—such as Harvard/MIT's 256+ neutral-atom arrays that spun out QuEra—rather than off-the-shelf commercial systems.)_ [1](https://www.reddit.com/r/QuantumComputing/comments/14z1580/whatre_the_best_universities_to_pursue_quantum/), [2](https://automatski.com/blog/quantum-computing-clusters-in-usa.html), [3](https://www.quera.com/press-releases/quera-computing-joins-harvard-led-12-million-doe-project-to-design-ai-driven-error-correction-for-fault-tolerant-quantum-computing)


### 3. Europe vs. USA: Key Structural Differences

|Comparison Factor|Europe|United States|
|---|---|---|
|**Number of Campus Installations**|**Higher (~12+ universities)** with commercial or EuroHPC-hosted systems.|**Lower (~5 universities)** with commercial on-campus systems.|
|**Dominant Hardware Tier**|**Entry-level & Mid-scale (€0.9M–€5M):** Heavy adoption of 5- to 24-qubit systems (especially **IQM Spark**) built specifically for classroom teaching and lab access.|**Flagship Enterprise ($10M–$30M+):** Universities partner with state governments and corporate giants to buy massive systems (**IBM System Two**, **IonQ Superion 256**, **D-Wave Advantage2**).|
|**Funding Model**|**Top-down public & sovereign grants:** Funded by EU initiatives (**EuroHPC JU**), national quantum strategies, and telecom partnerships (e.g., Telefónica in Spain).|**State economic hubs & philanthropy:** Funded by state-level tech hubs (e.g., Illinois's $500M IQMP investment) and private university endowments.|
|**Primary Campus Role**|**Undergraduate/Master's engineering training** + regional supercomputing access.|**Anchor ecosystems** designed to attract startups, defense contractors, and corporate R&D labs to campus research parks.|

## Specific curriculum and degree structures at these universities

**Universities with on-campus quantum computers integrate physical hardware directly into master’s and PhD hardware-engineering curricula—teaching cryogenics, nanofabrication, and pulse control—while universities without local hardware gain dedicated QPU access through regional consortia like the Midwest Quantum Collaboratory, QuantumCT, and EuroHPC JU.**

Here is how curriculum structures and consortia access models compare across the U.S. and Europe.


### 1. Curriculum & Degree Structures at Hardware-Hosting Universities

Universities that own physical quantum computers design their degree programs around **hardware-software co-design** rather than pure quantum algorithm theory. [1](https://www.csis.org/analysis/pioneering-quantum-supercomputing-integration-us-leadership-next-computing-era), [2](https://www.businesswire.com/news/home/20230830120669/en/Democratising-access-to-quantum-computing-IQM-Quantum-Computers-launches-IQM-Spark-for-universities-and-labs)

- **Hardware-Centric Core Coursework.** Programs like the University of Chicago’s Pritzker School of Molecular Engineering (which hosts IBM Quantum System Two and IonQ infrastructure) structure degrees around physical implementation:
    - **Device Physics & Fabrication.** Courses in solid-state semiconductor devices, quantum electronic materials, and hands-on nanofabrication cleanroom labs.
    - **Control & Measurement.** Dedicated coursework in quantum optics, quantum dissipation, cryogenic measurement, and pulse-level gate calibration. [1](https://pme.uchicago.edu/academics/masters-program/curriculum/quantum-engineering)    
- **Turnkey Teaching Labs (IQM Spark Model).** European universities hosting 5-qubit systems (such as Politecnico di Torino and Wrocław University of Science & Technology) use platforms like IQM Academy to train bachelor's, master's, and PhD students:
    - **Chip Design & Verification.** Students design superconducting layouts using tools like `KQCircuits` and run Quantum Characterization, Verification, and Validation (QCVV) benchmarks directly on local hardware.
    - **Unmetered Lab Assignments.** Because local runs carry zero per-shot cloud fees, instructors assign iterative error-mitigation and pulse-shaping labs to entire cohorts. [1](https://www.iqmacademy.com/explore/), [2](https://www.businesswire.com/news/home/20230830120669/en/Democratising-access-to-quantum-computing-IQM-Quantum-Computers-launches-IQM-Spark-for-universities-and-labs)   
- **U.S. Quantum Master's Expansion.** Even among U.S. institutions building dedicated degree pipelines—such as [Indiana University Bloomington's M.S. in Quantum Information Science](https://arxiv.org/html/2606.00841v1), UW–Madison, and the University of Maryland—programs increasingly pair core quantum algorithms with applied experimental tracks. [1](https://arxiv.org/html/2606.00841v1)

### 2. How Non-Hosting Universities Gain Dedicated Access: Regional Consortia

Because $10M–$30M enterprise systems are out of reach for individual departments, universities pool resources into **regional coalitions** that negotiate bulk QPU hours, shared testbeds, and joint federal grants. [1](https://www.quantumct.org/), [2](https://www.ionq.com/news/ionq-announces-partnership-with-quantumct-to-expand-quantum-computing-access), [3](https://www.eurohpc-ju.europa.eu/eurohpc-ju-opens-access-its-quantum-computers-2026-06-25_en)

### United States: Regional Innovation Engines & State Coalitions

- **[Midwest Quantum Collaboratory (MQC)](https://www.midwestquantum.org/) & Chicago Quantum Exchange (CQE).**
    - **Member Network.** Connects **Indiana University**, **Purdue University**, **University of Michigan**, **Michigan State**, **Ohio State**, **Northwestern**, **UIC**, and **WashU** alongside flagship hosts like the University of Chicago and Argonne/Fermilab.
    - **Access Model.** Member universities share specialized fabrication facilities, joint NSF Center for Quantum Technologies (CQT) testbeds, and regional hardware partnerships without duplicating multi-million-dollar CapEx. [1](https://quantum.research.purdue.edu/partnerships/), [2](https://news.iu.edu/college/live/news/52603-midwest-quantum-collaboratory-welcomes-five-new), [3](https://chicagoquantum.org/event/midwest-quantum-collaboration-entanglement-2026)
    
- **[QuantumCT](https://www.quantumct.org/) (Connecticut).**
    - **Member Network.** Led by **UConn** and **Yale University** with $121M+ in state backing and NSF Regional Innovation Engine funding.
    - **Access Model.** Operates a shared statewide testbed and secures bulk commercial runtime—such as its **150+ hour IonQ cloud runtime agreement** distributed across Connecticut universities, startups, and labs. [1](https://www.ionq.com/news/ionq-announces-partnership-with-quantumct-to-expand-quantum-computing-access), [2](https://www.quantumct.org/), [3](https://quantumctengine.uconn.edu/)

### Europe: Centralized Supercomputing Federation

- **[EuroHPC Joint Undertaking (EuroHPC JU)](https://www.eurohpc-ju.europa.eu/quantum-technologies/quantum-computing-access_en).**
    - **Federated Hardware Pool.** Links European university researchers to continent-wide systems—including **Euro-Q-Exa** (superconducting, Germany), **PIAST-Q** (trapped-ion, Poland), **VLQ** (superconducting, Czechia), and **Lucy** (photonic, France).
    - **Access Model.** Any researcher at a European university can apply via [EuroHPC JU Access Calls](https://access.eurohpc-ju.europa.eu/calls/61) (with monthly cut-offs) for **free 3- to 6-month QPU allocations** tightly coupled to Tier-0 classical supercomputers. [1](https://www.eurohpc-ju.europa.eu/eurohpc-ju-opens-access-its-quantum-computers-2026-06-25_en), [2](https://www.eurohpc-ju.europa.eu/quantum-technologies/quantum-computing-access_en), [3](https://access.eurohpc-ju.europa.eu/calls/61), [4](https://hpc-portal.eu/news/in-the-spotlight/eurohpc-ju-quantum-devices-and-hpc-qc-access-in-practice)
    

### 3. Consortia Comparison: U.S. vs. Europe

| Feature                           | U.S. Regional Consortia _(e.g., MQC, QuantumCT)_                                                                                   | European Federation _(EuroHPC JU)_                                                                       |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Governance & Funding**          | **Decentralized / State-Led:** Funded by NSF Regional Engines, state economic development grants, and industry memberships.        | **Centralized / Supranational:** Funded directly by the EU and participating member states.              |
| **How Universities Get QPU Time** | Shared access to an anchor university's system (e.g., UChicago) or coalition-purchased commercial cloud blocks (e.g., IonQ hours). | Peer-reviewed technical proposals submitted via a single portal for free QPU + supercomputer node hours. |
| **Primary Focus**                 | Startup incubation, defense/industry translation, and regional workforce pipelines.                                                | Sovereign hybrid quantum-HPC integration and open academic research.                                     |

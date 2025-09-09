
# **SGS.ai: A Quantum-Inspired Architecture for Relational Intelligence**

Welcome to the official wiki for the SGS.ai (Self-Generative Systems) project. This repository contains the theoretical foundations, technical specifications, and ongoing research for a novel architecture designed to bridge classical AI, quantum inspiration, and category-theoretic formalization.

The name "Tao te Ching" for this repository is intentional, as the core concept of SGS.ai is profoundly linked to the concept of Dao. Further discussion on this connection can be found on pages 5 and 6.

## **Overview: A New Paradigm**

SGS.ai moves beyond traditional neural networks by modeling intelligence not as a static pattern recognizer, but as a **dynamic, self-generative system that understands the relationships and transitions between states**. It is an architecture for machines that learn the **"physics of their world."**

The core innovation is the use of **HyperLogLog Sets (HLLSets)**—probabilistic data structures extended to support full set operations—as the fundamental unit of computation. This allows for extremely efficient, relational reasoning directly in hardware.

The project is built on three pillars:

1. **A Novel Mathematical Framework:** Using Category Theory and Sheaf Theory to formally define concepts like context, entanglement, and learning.
2. **A Quantum-Inspired Hardware Design:** An FPGA/ASIC architecture that leverages superposition-like states and entanglement-like correlations for energy-efficient computation.
3. **A Kinematic Model of Intelligence:** Where learning is framed as the optimization of transformations (morphisms) between states, rather than just the states themselves.

## **Core Concepts**

To understand SGS.ai, familiarize yourself with these key ideas:

* **🌐 The World of Things (WOT):** A relational ontology where meaning is defined by context and connections between entities, not by their intrinsic properties.
* **🧠 HLLSet (HyperLogLog Set):** The fundamental "neuron." A fixed-size, probabilistic data structure that represents a set of tokens through their hash collisions, supporting efficient union, intersection, and difference operations.
* **🕸️ Entanglement Graph (EG):** A graph where nodes are HLLSets and edges represent a strong relational similarity (e.g., Jaccard, Szymkiewicz–Simpson, or Bell State Similarity) between them.
* **🧬 Cortex:** A recursive, hierarchical abstraction of the Entanglement Graph that forms a structured memory, akin to a biological cortex. Formally defined as a sheaf over time.
* **➿ Morphism:** A transformation from one state to another. In SGS.ai, the actuation of the system is the application of a learned morphism to transition its brain state.
* **⚙️ Von Neumann Automata:** The self-generative loop (Constructor, Copier, Controller) that governs the dynamic evolution of the system's state.
* **SGS.ai project on Github**: <https://github.com/alexmy21/SGS.ai/tree/main>

## **Wiki Navigation**

Explore the framework through the following pages:

### **1. Theoretical Foundations**

* **[[[HLLSet Category](https://github.com/alexmy21/tao-te-ching/wiki/1.-HLLSet-Category)]]:** The category-theoretic formalization of HLLSets as objects and probabilistic relations as morphisms.
* **[[S[ub-Worlds as Sheaves](https://github.com/alexmy21/tao-te-ching/wiki/3.-Sub-Worlds-as-Sheaves-over-HLLSets)]]:** Modeling contextual domains as sheaves over HLLSets, with gluing conditions for consistency.
* **[[[Cortex as a Recursive Abstraction](https://github.com/alexmy21/tao-te-ching/wiki/4.-Cortex-as-a-Recursive-Abstraction-of-HLLSets)]]:** How the Cortex is built from Entanglement Graphs and exhibits a sheaf-like structure.
* **[[[The Kinematic Model](https://github.com/alexmy21/tao-te-ching/wiki/7.-SGS-Kinematics)]]:** The core thesis: intelligence as the optimization of morphisms between states.

### **2. Hardware Architecture & Implementation**

* **[[[SGS.ai on Chip - Technical Proposal](https://github.com/alexmy21/SGS.qi/wiki/6.-Technical-Proposal)]]:** The original proposal detailing the static-dynamic brain structure, perceptrons, and quantum-inspired properties.
* **[[[FPGA Cortex Category (FCort)](https://github.com/alexmy21/SGS.qi/wiki/4.-Cortex-as-a-Recursive-Abstraction-of-HLLSets)]]:** Implementing the abstract Cortex model in hardware with Merkle trees for verification.
* **Verilog Implementation Notes (TBD):** Code snippets and modules for key components (HLL cells, network fabric).

### **3. Mathematical Deep Dives**

* **[[[Similarity Metrics](https://github.com/alexmy21/tao-te-ching/wiki/A.1-Similarity-Metrics)]]:** A quantum-inspired measurement theory for HLLSets.
* **[[[Enhanced HLLSet Category](https://github.com/alexmy21/tao-te-ching/wiki/A.2-Enhanced-HLLSets)]]:** The latest update to HLLSet Category.
* **[[[FPGA Prototyping](https://github.com/alexmy21/tao-te-ching/wiki/A.3-FPGA-Prototyping)]]:** Examples of programmatic implementation of SGS.ai on FPGA hardware.

### **4. Applications & Future Work**

* **Semantic Drift Correction:** Using sheaf cohomology to detect and correct model inconsistency.
* **Quantum Hybridization:** Pathways to integrating quantum co-processors and algorithms.
* **Open Problems:** A list of unsolved challenges and research directions.

## **Getting Started**

**For Theorists & Mathematicians:** Begin with **HLLSet Category** and **Sub-Worlds as Sheaves**.
**For Engineers & Hardware Developers:** Start with the **SGS.ai on Chip - Technical Proposal** and then explore **FPGA Cortex Category (FCort)**.
**For the Curious Generalist:** Read the **The Kinematic Model** for a high-level overview of the core idea.

## **Project Status**

This project is in the **active research and prototyping phase**. The theoretical framework is well-established, and FPGA emulation of core components is underway. Contributions, discussions, and collaborations are welcome.

## **Authors & References**

* **Lead Researchers:** Alex Mylnikov, Alex Ledvin Lisa Park Inc.
* **AI Research Partner:** DeepSeek AI
* This project builds upon the work of Flajolet (HyperLogLog) and von Neumann (Self-Reproducing Automata), integrating them into a novel synthesis for AI.

---

*“A HLLSet is neither a set nor a hash—it is a relational echo of the data it approximates.”*

---

## References

1. <http://dx.doi.org/10.13140/RG.2.2.21512.12804>

### References to some other developments alternative to the mainstream AI

1. <https://github.com/SakanaAI/continuous-thought-machines?tab=readme-ov-file>
2. <https://eduand-alvarez.medium.com/evolutionary-pseudocode-with-ai-in-the-loop-bf4fca7eac97>
3. <https://medium.com/@rob.w.automation/neuroscience-rewired-part-5-the-consequences-of-clarity-bba36aad438f>

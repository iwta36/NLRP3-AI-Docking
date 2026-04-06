## 🧬 NLRP3-AI-Docking: Dual-Engine AI & Structural Screening

This repository contains the Python source code, curated datasets, and research paper detailing a hybrid computational pipeline for discovering novel small-molecule inhibitors of the NLRP3 inflammasome.

By integrating 2D ligand-based Machine Learning (Random Forest) with 3D structure-based deep learning molecular docking (GNINA), this pipeline provides a robust, cost-effective framework to filter and identify potent leads.

## 🚀 Overview

The NLRP3 inflammasome is a critical therapeutic target for various inflammatory and autoimmune disorders. Traditional experimental screening for small-molecule inhibitors is often costly and time-consuming.This project tackles this bottleneck by utilizing a "dual-engine" approach:Ligand-Based ML: Rapidly filters compounds based on 2D topological features using a Random Forest classifier.Structure-Based Docking: Evaluates the highest probability leads using 3D Convolutional Neural Network (CNN) scoring via GNINA to ensure precise spatial fit.

## 📂 Repository Contents & Data

Alongside the Python scripts and the original research paper, this repository includes the exact data files needed to replicate the study:

**NLRP3_labeled.csv**: The primary dataset curated from the ChEMBL database. It contains 866 compounds with their SMILES strings and experimental activity labels. Compounds are classified as "Active" (1) or "Inactive" (0) based on a threshold of $pIC50 \ge 6.0$.

**Docking-Approved.sdf**: A 3D Structure-Data File containing the conformations of the high-probability candidate molecules that successfully passed the Random Forest ML filter. These are pre-prepared and ready for immediate structural docking validation.

**ML_PAPER.pdf**: The full research paper detailing the methodology, feature extraction (2048-bit Morgan Fingerprints), and consensus analysis.

## 🧠 Pipeline Architecture

**1. Machine Learning (Scikit-Learn)**
  
Model: A Random Forest (RF) classifier utilizing 100 decision trees to prevent overfitting on high-dimensional fingerprint data.

Data Split: The dataset (NLRP3_labeled.csv) was divided into an 80% training set and a 20% stratified hold-out test set.

**2.Molecular Docking (GNINA)**

Target Structure: The high-resolution crystal structure of the NLRP3 pocket (PDB ID: 9SFG).

Scoring System: Employs GNINA's CNNscore (pose quality probability) and CNNaffinity (predicted binding constant) to evaluate protein-ligand complementarity of the compounds in Docking-Approved.sdf.

## 📊 Key Results

Machine Learning Performance: The RF model achieved an overall accuracy of 77%. For the active inhibitor class, it maintained a balanced precision and recall of 0.73, making it an excellent first-pass filter.

High-Affinity Leads: GNINA docking identified multiple high-confidence structural leads. The top candidate, Compound 2406, exhibited a CNNscore of 0.82 and a predicted pKd of 7.12 (~75 nM).

## 📄 Reference & Citation

This repository and the accompanying paper were developed as an academic course project. If you utilize this pipeline, dataset, or code in your own work, please credit the original author:

> **Tsele, Panagiota.** *"Decoding Inflammation: A Dual-Engine AI and Docking Strategy for NLRP3 Inhibition."* Unpublished academic project, Department of Biomedical Engineering, University of West Attica, Athens, Greece.

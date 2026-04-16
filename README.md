# Inference using Bayesian Network with Markov Blanket for Disease Diagnosis

## Overview
This project focuses on diagnosing diseases such as **Coronary Heart Disease** and **Stroke** using a Bayesian Network. Early prediction helps in preventive healthcare by analyzing relationships between multiple health risk factors.

---

## Dataset
**File:** `medical_diagnostic_dataset.csv`

### Features:
- Age_old  
- Hypertension  
- Obese  
- Diabetes  
- Smoker  
- HighCholesterol  
- HeartDisease  
- Stroke  
- Fatigue  
- ChestPain  

All variables are binary (0 or 1).

---

## Methodology

### 1. Bayesian Network
A Directed Acyclic Graph (DAG) is constructed where:
- Nodes = health variables  
- Edges = relationships between variables  

---

### 2. Model Learning
Conditional Probability Distributions (CPDs) are learned using:
- Bayesian Estimator  
- BDeu (Bayesian Dirichlet Equivalent Uniform) prior  

This helps avoid extreme probabilities (0 or 1) and improves stability.

---

### 3. Inference
- Performed using **Variable Elimination**
- Computes probability of query variables given evidence

---

### 4. Optimization
- **Markov Blanket** is used to reduce computation
- Includes:
  - Parents
  - Children
  - Co-parents (other parents of children)

---

## Workflow
- Load dataset  
- Define Bayesian Network structure  
- Create model  
- Learn CPDs using Bayesian Estimator  
- Perform inference using Variable Elimination  
- Predict probabilities  

---

## Key Concepts

### Bayesian Estimator (BDeu Prior)
- Prevents probability values of 0 or 1  
- Uses prior knowledge + data  
- Produces stable probability estimates  

---

### Markov Blanket
Used to reduce computation by focusing only on relevant variables for a node.

It includes:
- Parents  
- Children  
- Co-parents (other parents of children)  

---

### Variable Elimination
- Removes irrelevant variables  
- Computes required probability efficiently  
- Used for inference in Bayesian Networks  

---

## Results
- Model captures relationships among health factors effectively  
- Key risk contributors:
  - Hypertension  
  - Smoking  
  - High Cholesterol  
- Results align with medical knowledge  

---

## Conclusion
This project demonstrates how Bayesian Networks can be used for early disease prediction and risk analysis in healthcare systems.

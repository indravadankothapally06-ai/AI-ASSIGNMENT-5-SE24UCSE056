# Artificial Intelligence - Coursework Repository

**Author:** K.V.Indravadan reddy 
**Program:** B.Tech (Computer Science & Engineering)

## Overview
This repository contains a collection of four modular assignments demonstrating core Artificial Intelligence concepts. The projects range from adversarial search and semantic web querying to theoretical database exploration and probabilistic modeling. 

All programmatic implementations are written in Python and designed to execute as distinct, standalone proof-of-concept (PoC) scripts.

---

## Repository Structure

### 📁 [Task 1: Search Algorithms (Adversarial AI)]
This module explores deterministic and probabilistic decision-making in a zero-sum game environment (Tic-Tac-Toe).
* **Concepts Demonstrated:** Minimax, Alpha-Beta Pruning, Heuristic Depth-Limited Search, and Monte-Carlo Tree Search (MCTS).
* **Execution:** Tests evaluate the AI's ability to identify immediate winning tactical sequences versus blocking opponent threats.

### 📁 [Task 2: AI Travel Planner (Semantic Web)]
An AI reasoning engine that dynamically generates personalized tour itineraries by aggregating and inferencing data from disparate, pre-existing semantic knowledge bases.
* **Concepts Demonstrated:** Knowledge Graphs, Web Ontologies (Schema.org, GoodRelations, W3C Wine), and SPARQL.
* **Execution:** Utilizes the `rdflib` library to filter localized tourist and dining options against strict user budget constraints.

### 📁 [Task 3: Knowledge Graphs (Theory & Architecture)]
A comprehensive research report detailing the architectural pipeline required to build, automate, and query production-ready Knowledge Graphs.
* **Concepts Explored:** Property Graphs vs. Triple Stores, Graph Databases (Neo4j), Unstructured Extraction (LlamaIndex, GliNER), and Ontology Modeling (Protégé).

### 📁 [Task 4: Bayesian Networks (Probabilistic Inference)]
A pure Python implementation of a probabilistic graphical model designed for medical diagnosis reasoning.
* **Concepts Demonstrated:** Directed Acyclic Graphs (DAGs), Conditional Probability Tables (CPDs), the Chain Rule of Probability, and Marginalization.
* **Execution:** The engine performs both forward (causal) inference and backward (diagnostic) inference without relying on external data-science libraries.

---

## Setup & Execution

**Environment Requirements:**
* Python 3.x
* For Task 2 only, the `rdflib` library is required.

**Installation:**
To install the required dependencies (Ubuntu/Linux), run:
```bash
sudo apt update
sudo apt install python3-rdflib

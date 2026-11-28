# intelligent-bug-classifier
AI-powered bug analysis system using Laya and Ollama for automated bug classification, severity assessment, and semantic duplicate detection.



Bug Intelligence System

1. Project Overview

Bug Intelligence is an AI-powered bug analysis system that automates the initial validation of software bug reports.

Traditionally, QA engineers manually review bug reports to identify their category, severity and potential duplicates. This project uses Laya and Ollama to automate these activities.

The application accepts a CSV file containing bug reports, analyses each report and generates a new CSV file with the analysis results.

2. Key Features

Bug Category Classification: Uses Laya to classify bugs into categories such as Authentication, Performance, UI, Payment, Database and Other.

Severity Assessment: Uses Laya to evaluate bug severity on a scale of 0–4.

Duplicate Detection: Uses Ollama embeddings and cosine similarity to identify potential duplicate bug reports.

Similarity Ranking: Finds the most similar existing bug report for each submitted bug.

CSV Processing: Reads bug reports from an input CSV and generates an output CSV containing analysis results.

Streamlit Dashboard: Provides an interface to upload CSV files, execute analysis and download results.

3. Technologies Used

Technology

Purpose

Python

Core programming language

Laya

Bug category classification and severity assessment

Ollama

Local embedding generation

nomic-embed-text

Text embedding model

Cosine Similarity

Semantic similarity calculation

Pandas

CSV reading and processing

Streamlit

Web application interface

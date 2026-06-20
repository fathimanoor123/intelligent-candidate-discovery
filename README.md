# Intelligent Candidate Discovery & Ranking

## Overview

This project was developed for the Data & AI Challenge.

The goal is to build an AI-powered candidate ranking system that goes beyond traditional keyword matching and identifies candidates based on professional experience, technical skills, career progression, and behavioral engagement signals.

## Dataset

The dataset contains candidate profiles with:

* Profile information
* Career history
* Education
* Skills
* Certifications
* Languages
* Behavioral signals

A total of 100,000 candidate profiles were processed.

## Methodology

The ranking engine computes a composite score using:

### Experience Score

Candidates with relevant experience levels receive higher scores.

### Career Score

Relevant roles such as:

* AI Engineer
* Machine Learning Engineer
* Data Scientist
* Backend Engineer
* Data Engineer

receive additional weight.

### Skill Score

Important AI and Retrieval skills were prioritized:

* NLP
* Fine-tuning LLMs
* FAISS
* Pinecone
* Milvus
* Weaviate
* Embeddings
* RAG

### Behavioral Signals

The model incorporates:

* Open to Work status
* Recruiter Response Rate
* GitHub Activity
* Interview Completion Rate

## Output

The final system generates:

* candidate_id
* rank
* score
* reasoning

for the top-ranked candidates.

## Technologies Used

* Python
* Google Colab
* Pandas
* JSON

## Results

The solution processed 100,000 candidate profiles and generated a ranked shortlist for recruiter review.

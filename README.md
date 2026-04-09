# Job Postings LLM Classifier

A lightweight NLP pipeline that classifies job postings by business function and extracts AI-related skills using Large Language Models (LLMs).

## Project Overview

This project collects job postings data from LinkedIn, then uses LLM-based prompt engineering to:
1. Classify each job into a business function (Finance, Marketing, Engineering, etc.)
2. Identify whether the job requires AI-related skills
3. Extract specific AI skills mentioned in job descriptions

## Data
- 197 job postings collected from LinkedIn across 5 business functions
- Fields: job title, company, business function, AI required (Yes/No), AI skills

## Methods
- **Data Collection**: LinkedIn public job search API (no login required)
- **Classification**: Zero-shot LLM classification via Qwen API (OpenAI-compatible)
- **Prompt Engineering**: Structured prompts with constrained output format for reliable parsing
- **Quality Control**: Manual review of edge cases and inconsistent outputs

## Results
- 5 business functions identified: Finance, Marketing, Engineering, Human Resources, Data & Analytics
- AI skill penetration varies significantly across business functions
- Most common AI skills: Python, Machine Learning, Data Analysis

## Tech Stack
- Python, Pandas
- Qwen API (LLM)
- Matplotlib
- BeautifulSoup, Requests

## File Structure
```
├── data_collection.ipynb   # LinkedIn scraping pipeline
├── classification.ipynb    # LLM classification & AI skill extraction  
├── visualization.ipynb     # Charts and analysis
├── jobs_raw.csv            # Raw collected data
├── jobs_classified.csv     # Data with business function labels
└── jobs_final.csv          # Final dataset with AI skill annotations
```
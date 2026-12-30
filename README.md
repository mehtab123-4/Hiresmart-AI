# Hiresmart-AI
**Live demo:** https://zippy-squirrel-9c8d12.netlify.app

## Purpose

HireSmart AI reads a resume and predicts its job category, helping HR teams sort many resumes quickly.

## Features
- Upload a PDF or TXT resume, or paste the text
- Category prediction with a TF-IDF and Logistic Regression model
- AI agent (Gemini) that calls the model through an MCP tool
- REST API built with FastAPI

## How it works
1. The website sends the resume text to an n8n webhook.
2. The AI agent (MCP client) calls the `predict_resume_category` tool on the MCP server.
3. The tool sends a POST request to the FastAPI `/predict` endpoint in Google Colab (through ngrok).
4. The predicted category is returned to the website.

## Files
- `index.html`: website
- `hire (1).ipynb`: model training and FastAPI backend
- `HireSmart_AI_n8n_workflow.json`: MCP server, MCP client and AI agent
- `Resume.csv.zip`: training dataset

## Technologies
Python, scikit-learn, FastAPI, MCP, n8n, Google Gemini, HTML, CSS, JavaScript

## Limitations
The live demo works only while the Colab backend and n8n workflow are running. The prediction is a suggestion, not a hiring decision.

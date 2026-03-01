# Aram-Radif-AI-LLM-Application-with-Prompt-Flow-Microsoft-Foundry-

Get started with prompt flow to develop language model apps in the Microsoft Foundry

 AI Engineer – LLM Application with Prompt Flow (Microsoft Foundry)
Overview
This repository demonstrates how to develop, optimize, and deploy Large Language Model (LLM) applications using Prompt Flow in the Microsoft Foundry portal and Azure Machine Learning.
The focus is on:
•	Building reusable LLM workflows (flows)
•	Optimizing prompt performance
•	Deploying models and flows at scale
•	Monitoring metrics and evaluation
________________________________________
 Project Structure
/ai-promptflow-project
│
├── README.md
├── /flows
│   ├── travel-chat-flow.json
│   └── news-classification-flow.json
├── /scripts
│   ├── deploy_model.py
│   ├── test_endpoint.py
│   └── prompt_optimization.py
├── /data
│   ├── sample_news_articles.csv
│   └── large_news_dataset.csv
└── /docs
    └── metrics_dashboard.png
________________________________________
 README / Documentation
Project Objective
Develop a generative AI solution that:
•	Classifies news articles into categories
•	Acts as a travel assistant chatbot
Key AI Engineer deliverables:
•	Reusable and optimized prompt flows
•	Endpoint deployment with secure Azure OpenAI integration
•	Monitoring and evaluation using groundedness, relevance, coherence, fluency, and similarity metrics
•	Incorporates prompt engineering, context enrichment, RAG, and fine-tuning strategies
________________________________________
Development Lifecycle
Stage	AI Engineer Tasks	Output
Initialization	Define objectives, categories, and sample dataset	Initial prompt & flow design
Experimentation	Build and test flow with small dataset	Iterative improvements, prompt tuning
Evaluation & Refinement	Test flow against large dataset, optimize	Optimized flow, accuracy assessment
Production	Deploy flow, monitor endpoint performance	Scalable, reliable LLM application
________________________________________
Core Components of a Flow
•	Inputs: Data passed into the flow (question, chat_history, news_text)
•	Nodes: Tools that process data (LLM tool, Python tool, Prompt tool)
•	Outputs: Result from flow (model_answer, category_label)
________________________________________
Example: Prompt Engineering Patterns
1️ Persona Prompt
# system:
Objective: Assist users as a seasoned travel agent
Capabilities:
  - Provide personalized travel suggestions
  - Recommend accommodations and itineraries
Instructions:
  - Engage professionally
  - Provide accurate context-aware advice

{% for item in chat_history %}
# user: {{item.inputs.question}}
# assistant: {{item.outputs.answer}}
{% endfor %}

# user: {{question}}
Effect: Tailors output for context and role-specific advice.
2️ Suggest Better Questions
# system:
You're an AI chef advising on menus. Be approachable and provide clarifying questions.
# user:
I have to host a dinner party for four. What should I cook?
Output: Model suggests clarifying questions, improving response relevance.
3️ Output Template
# system:
You're an AI assistant for sports reporters.
# user:
What happened in the 2018 Soccer World Cup final? Format: date, location, teams, score, notable events
Output Example:
Match Date: July 15, 2018
Location: Luzhniki Stadium, Moscow, Russia
Teams Competing: France vs. Croatia
Final Score: France 4, Croatia 2
Notable Events:
1. Own goal by Mandzukic
2. Pogba free kick
3. Mbappé scores at 19
4. Controversial penalty
________________________________________
 Deployment Steps
Deploy GPT-4o Model
# deploy_model.py
from azure.ai.openai import OpenAIClient

client = OpenAIClient(endpoint="<YOUR_ENDPOINT>", api_key="<YOUR_KEY>")

deployment = client.deploy_model(
    model_name="gpt-4o",
    deployment_name="travel-assistant",
    rate_limit=50000,  # TPM
    content_filter="DefaultV2"
)
print("Deployment status:", deployment.status)
Test Endpoint
# test_endpoint.py
import requests

endpoint_url = "https://<your-endpoint>.openai.azure.com/openai/deployments/gpt-4o/chat/completions?api-version=2023-03-15-preview"
headers = {"api-key": "<YOUR_KEY>"}
data = {"messages":[{"role":"user","content":"I have one day in London, what should I do?"}]}

response = requests.post(endpoint_url, headers=headers, json=data)
print(response.json())
________________________________________
 Monitoring Metrics
Metric	Description
Groundedness	Output aligns with input/data source
Relevance	Output is pertinent to the question
Coherence	Logical flow and readability
Fluency	Linguistic and grammatical accuracy
Similarity	Match to expected or ground truth
Recommendation: Evaluate outputs continuously, and revert to Experimentation if performance drops.
________________________________________
 Cost-Performance Analysis
•	GPT-4o: Best for multimodal (text+vision), high throughput
•	Phi-4-reasoning: +4% reasoning accuracy, -22% token cost, slightly faster
•	Optimize flow with prompt engineering → RAG → fine-tuning
________________________________________
 Summary of Skills Demonstrated
•	Prompt Engineering: Created reusable patterns for reasoning, persona, format, reflection
•	Flow Design: Standard, chat, and evaluation flows for LLM orchestration
•	Model Deployment: GPT-4o on Azure OpenAI, endpoints, TPM rate limits
•	Performance Monitoring: Groundedness, relevance, fluency, similarity
•	Optimization Techniques: Prompt patterns, RAG integration, few-shot/fine-tuning
•	Scalable Architecture: Multi-node flows, endpoint deployment, compute session management
________________________________________
 Resources
•	Microsoft Foundry Portal
•	Prompt Flow Documentation
•	Microsoft Foundry Discord & Developer Forum
________________________________________
The repo contains:
•	Scripts for deployment, testing, and prompt optimization
•	Example flows and datasets
•	Metrics and monitoring documentation
•	README designed for AI Engineer role demonstration

--

Aram Radif



# Academic Research Agent

## Overview

This is an AI-powered academic research agent that helps researchers explore the academic landscape surrounding seminal papers. The agent uses a multi-agent architecture with specialized sub-agents to analyze papers, find citations, and suggest future research directions.

## Agent Architecture

The system consists of:
- **Main Agent**: Orchestrates the research workflow and manages sub-agents
- **Sub-agents**: 
  - Paper analysis agent - analyzes the core contributions of seminal works
  - Citation search agent - finds recent papers citing the seminal work via Google Search
  - Research direction agent - proposes future research based on the analysis

## Quick Start

### Prerequisites

- Python 3.11+
- Google Cloud CLI (`gcloud`)
- A Google Cloud Project with billing enabled

### Setup

1. Clone the repository:
```bash
git clone <your-repo-url>
cd academic-research
```

2. Install dependencies:
```bash
pip install poetry
poetry install
```

3. Configure Google Cloud credentials:
```bash
export GOOGLE_GENAI_USE_VERTEXAI=true
export GOOGLE_CLOUD_PROJECT=<your-project-id>
export GOOGLE_CLOUD_LOCATION=europe-west1
```

4. Authenticate:
```bash
gcloud auth application-default login
gcloud auth application-default set-quota-project $GOOGLE_CLOUD_PROJECT
```

## Running Locally

Run the agent using ADK:
```bash
adk run academic_research
```

Or via web interface:
```bash
adk web
```

## Deployment to Google Cloud Run

Deploy the agent to Google Cloud Run with this single command:

```bash
gcloud run deploy academic-research-agent \
   --source . \
   --region europe-west1 \
   --allow-unauthenticated \
   --memory 4Gi \
   --cpu 2 \
   --max-instances 1 \
   --concurrency 50 \
   --timeout 300 \
   --set-env-vars GOOGLE_CLOUD_PROJECT=$PROJECT_ID \
   --set-env-vars GOOGLE_CLOUD_LOCATION=europe-west1
```

After deployment, you'll receive a service URL to access your agent.

## Usage Example

1. Provide a seminal paper (PDF, DOI, or URL)
2. The agent analyzes the paper's core contributions
3. Searches for recent citing papers
4. Suggests potential future research directions

## Testing

Run tests with:
```bash
python3 -m pytest tests
```

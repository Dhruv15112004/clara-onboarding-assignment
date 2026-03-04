Clara AI Onboarding Automation Pipeline
Overview

This project implements a zero-cost automation pipeline for converting customer call transcripts into configurations for a Retell AI voice agent.

The system processes:

Demo calls → generate initial agent configuration

Onboarding calls → update agent configuration

The pipeline is built using n8n running locally with Docker.

Architecture
Call Transcript
      ↓
n8n Workflow
      ↓
LLM Processing
      ↓
Structured Memo JSON
      ↓
Retell Agent Spec JSON
      ↓
Versioned Outputs
Pipelines
Pipeline A — Demo Call → Preliminary Agent

Steps:

Demo Transcript
→ Extract account memo
→ Generate Retell agent specification
→ Store as version v1

Outputs:

outputs/accounts/account_001/v1/memo.json
outputs/accounts/account_001/v1/agent_spec.json
Pipeline B — Onboarding Call → Agent Update

Steps:

Onboarding Transcript
→ Detect updates
→ Load existing memo.json
→ Merge updates
→ Generate v2 memo
→ Generate v2 agent spec
→ Generate changelog

Outputs:

outputs/accounts/account_001/v2/memo.json
outputs/accounts/account_001/v2/agent_spec.json
outputs/accounts/account_001/changes.md
Batch Processing

The workflow processes multiple transcripts automatically:

dataset/demo_calls/*.txt
dataset/onboarding_calls/*.txt

Each transcript pair generates a separate account:

account_001
account_002
account_003
Running Locally

Start n8n:

docker compose up -d

Open:

http://localhost:5678

Import workflow:

workflows/automation_pipeline.json

Run workflow.

Output Structure
outputs/accounts/account_001/
│
├── v1
│   ├── memo.json
│   └── agent_spec.json
│
├── v2
│   ├── memo.json
│   └── agent_spec.json
│
└── changes.md
Known Limitations

LLM output may require validation

Error handling can be improved

Workflow assumes consistent transcript formatting

Future Improvements

Production version could include:

S3 storage

Queue based processing

API integration with Retell

Observability + logging

CI/CD pipeline

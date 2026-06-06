# TME Engineering Knowledge Hub Agent

## Overview

The TME Engineering Knowledge Hub Agent is a low-cost, AI-assisted knowledge discovery platform designed to help engineers understand, navigate, and contribute to TME knowledge more efficiently.

The goal of this project is to provide a single conversational interface where engineers can ask natural language questions about TME and receive structured answers with references to:

- TME components
- GitHub repositories
- Confluence documents
- Component owners
- Runbooks
- Troubleshooting guides
- Operational workflows
- Onboarding information

This project starts as a personal proof of concept and is intentionally designed with a clear path to future production integration into the wider TME organization.

---

## Problem Statement

TME knowledge is currently spread across multiple sources such as:

- GitHub repositories
- Confluence pages
- Slack discussions
- Runbooks
- Terraform modules
- Concourse pipeline definitions
- Individual engineers’ knowledge
- Operational and onboarding notes

As TME grows, this creates challenges for:

- New joiners trying to understand how TME works
- Engineers looking for the right repository or document
- Teams trying to identify the right owner or escalation path
- Stakeholders trying to understand component boundaries
- Contributors trying to maintain accurate and updated documentation

This project aims to reduce that friction by centralizing TME knowledge into a structured, searchable, and eventually conversational knowledge hub.

---

## Project Goals

The main goals of this project are:

1. Build a structured knowledge hub for TME using markdown and metadata files.
2. Enable natural language Q&A over TME knowledge.
3. Help engineers discover components, repositories, documents, owners, and runbooks.
4. Keep the first version low-cost and lightweight.
5. Create a clear path for future Slack integration.
6. Support future GitHub-based knowledge updates through pull requests.
7. Establish a foundation for future agentic AI enhancements in TME.

---

## What This Project Will Build

The initial proof of concept will build the following capabilities:

### 1. Curated Knowledge Hub

A structured knowledge base containing:

- General TME overview
- Component-level documentation
- Runbooks
- FAQs
- Ownership information
- Repository mappings
- Confluence references

The source of truth will live in the repository under the knowledge/ directory and can be synced to Amazon S3 for runtime use.

---

### 2. Metadata-Driven Knowledge Model

The project uses YAML metadata files to make knowledge discoverable and machine-readable.

Examples include:

- knowledge-catalog.yaml
- component-catalog.yaml
- repo-catalog.yaml
- owner-catalog.yaml
- confluence-catalog.yaml

These catalogs allow the agent to answer questions such as:

- What is TME?
- What are the main TME components?
- Who owns central patch management?
- Which GitHub repos are related to EKS automation?
- Where is the Confluence page for observability onboarding?
- What should I check if CLM alerts are not reaching Slack?

---

### 3. Local Knowledge Engine

The first implementation will include a local Python-based knowledge engine that can:

- Load markdown files
- Load YAML metadata catalogs
- Resolve the most relevant component
- Resolve owners, repositories, and Confluence references
- Return structured answers with source references
- Identify low-confidence or unknown questions

This allows the core logic to be tested locally before adding AWS Lambda or Slack.

---

### 4. Knowledge Validation

A validation script will ensure the knowledge hub remains consistent.

The validator checks that:

- Required folders exist
- Required metadata files exist
- YAML files are valid
- Catalog references point to real files
- Components map to valid owners
- Components reference valid repositories
- Components reference valid Confluence pages

This prevents broken or stale knowledge from being published.

---

### 5. AWS-Based POC Runtime

The proof of concept is planned to use a lightweight AWS serverless architecture.

Target AWS services:

- Amazon S3
- AWS Lambda
- AWS Lambda Function URL
- Amazon SQS
- AWS Systems Manager Parameter Store
- Amazon CloudWatch Logs

The intended POC flow is:

text Slack POC Workspace   ↓ Lambda Function URL   ↓ Receiver Lambda   ↓ SQS   ↓ Worker Lambda   ↓ TME Knowledge Engine   ↓ S3 Knowledge Hub   ↓ Slack Response 

This architecture avoids expensive managed AI or vector services during the POC phase.

---

### 6. Future Slack Integration

The stakeholder demo is expected to use a Slack-like conversational interface.

The future Slack flow will allow users to ask plain English questions such as:

text How does central patch management work? 

text Which repo contains scheduler_creator? 

text Who owns observability? 

The agent will respond with:

- Answer
- Matched component
- Owner
- Related repositories
- Related Confluence documents
- Source files
- Confidence level

---

## What This Project Will Not Do Initially

The initial proof of concept will intentionally avoid:

- Bedrock Knowledge Bases
- OpenSearch or vector databases
- Expensive always-on infrastructure
- GitHub write access
- Automated production changes
- Direct modification of S3 knowledge files from Slack
- Automated remediation of AWS resources
- Sensitive production incident ingestion

These capabilities may be considered later if the POC is accepted by stakeholders.

---

## Future Enhancements

The project is designed to evolve beyond a simple Q&A assistant.

Potential future enhancements include:

### 1. Slack-Based Knowledge Updates via Pull Requests

Users will be able to propose knowledge changes from Slack.

Example:

text Update the central patch management page to mention that scheduler_creator handles SSM document sharing. 

The agent will:

1. Identify the relevant markdown or metadata file.
2. Generate a proposed change.
3. Show a preview in Slack.
4. Create a GitHub branch.
5. Open a pull request.
6. Request reviewers.
7. Wait for approval.
8. Sync approved changes to S3 after merge.

The agent will not directly modify the production knowledge base.

---

### 2. GitHub Repository Intelligence

The agent may be enhanced to read approved GitHub repositories and answer questions such as:

- What does this repository do?
- Where is this Lambda function defined?
- Which Terraform module provisions this resource?
- Who owns this repository?
- Which files are related to a given component?

---

### 3. Knowledge Gap Detection

When the agent cannot answer a question confidently, it can log the question as a knowledge gap.

This helps identify:

- Missing documentation
- Missing runbooks
- Incorrect ownership metadata
- Missing repo mappings
- Frequently asked questions that are not documented

---

### 4. Feedback Loop

Future Slack responses may include feedback actions such as:

- Helpful
- Not helpful
- Wrong owner
- Wrong source
- Missing document

This feedback can be used to improve the knowledge hub over time.

---

### 5. Production-Grade Retrieval

If the POC is accepted and adopted by the TME organization, the retrieval layer can be enhanced using:

- Amazon Bedrock Knowledge Bases
- Vector search
- Semantic retrieval
- Hybrid search
- Confluence ingestion
- GitHub ingestion pipelines

---

## Repository Structure

text tme-engineering-knowledge-hub-agent/   README.md    knowledge/     curated/       overview/         tme-overview.md        components/         eks.md         observability.md         central-patch-management.md         concourse.md         slingshot.md        runbooks/         clm-alerts-not-reaching-slack.md         ssm-document-sharing.md         iam-role-cleanup.md      metadata/       knowledge-catalog.yaml       component-catalog.yaml       repo-catalog.yaml       owner-catalog.yaml       confluence-catalog.yaml       people-catalog.yaml      evaluations/       golden-questions.yaml    src/     tme_agent/       __init__.py       core.py       models.py       catalog_loader.py       markdown_loader.py       retriever.py       component_resolver.py       owner_resolver.py       repo_resolver.py       confluence_resolver.py       response_builder.py       validate_knowledge.py      receiver/       app.py       slack_signature.py      worker/       app.py       slack_client.py    infra/     terraform/       backend.tf       providers.tf       variables.tf       s3.tf       sqs.tf       lambda_receiver.tf       lambda_worker.tf       lambda_function_url.tf       iam.tf       ssm.tf       cloudwatch.tf    tests/     test_catalog_integrity.py     test_retriever.py    requirements.txt   .gitignore 

---

## Directory Responsibilities

### knowledge/

Contains the source-of-truth knowledge files for the project.

This folder is expected to be synced to S3 for runtime use.

---

### knowledge/curated/

Contains human-curated markdown files.

These documents explain TME at different levels:

- Overview
- Components
- Runbooks
- Known issues
- FAQs

---

### knowledge/curated/overview/

Contains general TME overview content.

Example:

text knowledge/curated/overview/tme-overview.md 

This file explains:

- What TME is
- Why TME exists
- How TME works
- Main TME components
- Key stakeholders and people involved
- Where knowledge lives

---

### knowledge/curated/components/

Contains one markdown file per TME component.

Examples:

text eks.md observability.md central-patch-management.md concourse.md slingshot.md 

Each component document should describe:

- Summary
- Purpose
- Architecture
- AWS services used
- Related GitHub repositories
- Related Confluence pages
- Ownership
- Common questions
- Troubleshooting notes
- Known limitations

---

### knowledge/curated/runbooks/

Contains operational and troubleshooting runbooks.

Examples:

text clm-alerts-not-reaching-slack.md ssm-document-sharing.md iam-role-cleanup.md 

---

### knowledge/metadata/

Contains structured YAML catalogs used by the agent.

These files make the markdown knowledge machine-readable.

---

### knowledge/evaluations/

Contains test questions used to validate retrieval and answer quality.

Example:

text golden-questions.yaml 

---

### src/tme_agent/

Contains the core Python knowledge engine.

This package should remain independent of Slack and AWS infrastructure wherever possible.

The core engine should expose a function similar to:

python ask_tme(question: str) -> TmeAnswer 

This makes the engine reusable across:

- CLI
- Lambda
- Slack
- Streamlit
- Future APIs

---

### src/receiver/

Contains the Slack receiver Lambda code.

Responsibilities:

- Receive Slack events
- Verify Slack signatures
- Acknowledge Slack quickly
- Push messages to SQS

---

### src/worker/

Contains the worker Lambda code.

Responsibilities:

- Read messages from SQS
- Invoke the TME knowledge engine
- Format the response
- Send the answer back to Slack

---

### infra/terraform/

Contains infrastructure as code for the AWS POC.

Planned resources:

- S3 knowledge bucket
- SQS queue and DLQ
- Lambda receiver
- Lambda worker
- Lambda Function URL
- IAM roles and policies
- SSM parameters
- CloudWatch log groups

---

## Knowledge Publishing Model

The repository is the authoring source of truth.

The knowledge/ folder can be synced to S3:

text GitHub repository   ↓ knowledge/   ↓ S3 bucket   ↓ Lambda worker   ↓ Agent response 

For the POC, this sync can be manual.

Future enhancement:

text GitHub push to main   ↓ Validate knowledge   ↓ Run tests   ↓ Sync knowledge/ to S3 

---

## Governance Model

The knowledge hub should follow a controlled contribution model.

The agent may assist with knowledge updates, but it should not directly modify approved knowledge.

Recommended future workflow:

text User requests update in Slack   ↓ Agent drafts proposed change   ↓ Agent creates GitHub PR   ↓ Reviewers approve   ↓ Merge to main   ↓ Knowledge syncs to S3 

This preserves:

- Review control
- Audit history
- Git-based versioning
- Ownership accountability
- Safe publishing

---

## Low-Cost POC Principles

This project is intentionally designed to be cost-conscious.

Initial POC principles:

- Use markdown and YAML instead of a managed vector database.
- Use local keyword/BM25 search before semantic search.
- Use Lambda instead of always-on compute.
- Use Lambda Function URL instead of API Gateway for the POC.
- Use SQS for asynchronous processing.
- Use S3 for low-cost knowledge storage.
- Avoid NAT Gateway.
- Avoid OpenSearch.
- Avoid Bedrock Knowledge Bases initially.
- Keep CloudWatch log retention short.
- Use an isolated AWS account with budget alerts.

---

## Security Principles

The POC should follow these security principles:

- Do not store secrets in Git.
- Use SSM Parameter Store or Secrets Manager for tokens.
- Verify Slack request signatures.
- Use least-privilege IAM roles.
- Keep GitHub access read-only for the initial POC.
- Do not ingest sensitive production data.
- Do not give the agent permission to modify AWS resources.
- Do not allow direct production knowledge updates without PR review.

---

## Initial Implementation Plan

### Phase 1: Knowledge Foundation

- Create TME overview markdown.
- Create first component markdown files.
- Create metadata catalogs.
- Add knowledge validation script.

### Phase 2: Local Knowledge Engine

- Load markdown and YAML.
- Resolve components.
- Return structured answers.
- Add source references.
- Add confidence score.

### Phase 3: AWS POC Runtime

- Store knowledge in S3.
- Add Lambda receiver.
- Add SQS queue.
- Add Lambda worker.
- Read knowledge from S3.
- Return answers through Slack.

### Phase 4: Slack POC

- Create Slack app in a POC workspace.
- Enable plain-English direct messages.
- Route Slack events to Lambda Function URL.
- Reply with structured answers.

### Phase 5: Stakeholder Demo

- Prepare demo questions.
- Show architecture.
- Show low-cost design.
- Show future roadmap.
- Demonstrate how this can become an official TME capability.

---

## Example Questions

The agent should eventually answer questions such as:

text What is TME? 

text How does TME work? 

text Who are the people involved in TME? 

text What are the main TME components? 

text Who owns central patch management? 

text Which repos are related to EKS automation? 

text Where is the Confluence document for observability onboarding? 

text What should I check if CLM alerts are not reaching Slack? 

text Where should SSM child document sharing happen? 

text Which repo contains scheduler_creator? 

---

## Expected Answer Format

The agent should return answers in a predictable structure.

Example:

text Answer: Central Patch Management provides centralized patch scheduling and execution across onboarded AWS member accounts using SSM Automation.  Component: Central Patch Management  Owner: TME Platform  Related repositories: - tme-central-patch-management - tme-ssm-documents  Confluence: - Central Patch Management Architecture - Member Account Onboarding Guide  Sources: - knowledge/curated/components/central-patch-management.md - knowledge/metadata/component-catalog.yaml  Confidence: High 

---

## Development Setup

Create a virtual environment:

bash python -m venv .venv source .venv/bin/activate 

Install dependencies:

bash pip install -r requirements.txt 

Run knowledge validation:

bash python -m src.tme_agent.validate_knowledge 

Future local test command:

bash python -m src.tme_agent.core "What is TME?" 

---

## Current Status

This project is currently in the proof-of-concept stage.

Current focus:

- Establish the knowledge structure.
- Validate metadata and document references.
- Build the local knowledge engine.
- Prepare the AWS Lambda and Slack integration path.

---

## Long-Term Vision

The long-term vision is to evolve this project into a TME engineering knowledge assistant that can:

- Help engineers onboard faster
- Reduce repeated questions
- Improve documentation discoverability
- Identify knowledge gaps
- Assist with GitHub repository discovery
- Guide engineers to the correct owner or escalation path
- Support governed documentation updates through pull requests
- Become an official TME Slack-integrated engineering assistant

---

## Project Principle

The agent should be helpful, but not authoritative without sources.

Every important answer should be backed by source references from:

- Markdown knowledge files
- Metadata catalogs
- GitHub repositories
- Approved Confluence references

If the agent cannot answer confidently, it should say so and record the gap for improvement.
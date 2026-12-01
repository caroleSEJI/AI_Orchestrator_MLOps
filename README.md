# AI Orchestrator – Multi-Agent MLOps Platform

An LLM-powered multi-agent platform designed to orchestrate Machine Learning workflows, automate ML project generation, manage model artifacts, and support real-time inference through natural language interaction.

This repository presents an anonymized technical case study of a multi-agent MLOps architecture developed in a Network Intelligence research environment.

## 1. Overview

The AI Orchestrator is a modular platform designed to simplify Machine Learning operations through natural language interaction and specialized AI agents.

Users submit requests through a chatbot interface. An LLM interprets each request, identifies the required capabilities, and produces structured intent information. A planning component then determines the necessary execution steps, which are routed to specialized agents.

The platform supports independent ML operations, allowing users to request individual capabilities such as dataset analysis, model training, inference, monitoring, or API generation without necessarily triggering the entire ML lifecycle.

The architecture combines:

- LLM-based intent analysis and orchestration
- Multi-agent task execution
- Retrieval-Augmented Generation (RAG)
- Automated Machine Learning workflows
- Experiment tracking and model artifact management
- Event-driven real-time data processing
- Containerization and Kubernetes deployment configurations
- LLM observability and execution monitoring

## 2. Key Features

### Natural Language Interaction

- Chatbot-based user interaction.
- LLM-powered request interpretation.
- Structured intent extraction using Pydantic.
- Dynamic workflow planning and task routing.
- Support for independent ML operations.

### Multi-Agent Architecture

The platform uses specialized agents with dedicated responsibilities.

| Agent / Component | Responsibility |
|---|---|
| Intent Analyzer | Interprets user requests and extracts structured intent |
| Planner Agent | Creates an ordered execution plan |
| Router Agent | Routes workflow steps to specialized handlers |
| Trainer Agent | Generates and executes ML training projects |
| Inference Agent | Performs predictions using trained models |
| Monitoring Agent | Collects monitoring information |
| Network Agent | Handles network-related analysis and telemetry |
| API Agent | Supports API project generation |
| Dashboard Agent | Generates monitoring dashboards |
| Query Agent | Executes structured dataset queries |

### Automated Machine Learning

- Dynamic dataset resolution.
- Dataset profiling and problem-type detection.
- Feature and target identification.
- Empirical model selection.
- Automated training project generation.
- Model evaluation and artifact management.

### Model Lifecycle Management

MLflow is integrated to track experiments and manage model artifacts.

Tracked information includes:

- Training runs.
- Model parameters.
- Evaluation metrics.
- Model artifacts.
- Experiment results.

The architecture also supports selecting model candidates based on evaluation metrics and retrieving model artifacts for inference.

### Real-Time Processing with Apache Kafka

Apache Kafka supports event-driven network telemetry processing.

The implemented pipeline includes:

1. Publishing telemetry samples as JSON events.
2. Sending events to the `network-telemetry` topic.
3. Consuming and validating telemetry messages.
4. Persisting incoming samples into a structured dataset.
5. Processing events through a dedicated inference consumer.
6. Measuring prediction latency and tracking model updates.

The inference consumer can detect changes to the model artifact and reload the model dynamically.

### LLM Observability with Langfuse

Langfuse is integrated to provide observability into selected LLM-powered components.

The integration includes:

- Instrumentation using the `@observe` decorator.
- Tracing of instrumented operations.
- Visibility into LLM-related execution.
- Support for investigating and analyzing AI workflow behavior.

Langfuse complements MLflow: Langfuse focuses on LLM observability, while MLflow tracks ML experiments and model artifacts.

### RAG and LLM-Based Project Generation

The project generation workflow combines LLM capabilities with Retrieval-Augmented Generation.

Its capabilities include:

- Context retrieval from a knowledge base.
- Prompt-based project generation.
- Structured extraction of generated files.
- Dynamic integration of model metadata.
- Generation of API and deployment-related project files.

### Human-in-the-Loop and Project Validation

A manual review checkpoint is included in the CLI project-generation workflow.

Users can inspect and modify generated project files before technical validation and Docker execution.

The workflow also includes:

- Project structure validation.
- Deterministic repair mechanisms for selected errors.
- LLM-based project file regeneration.
- Subsequent validation attempts.
- Runtime API and inference checks where applicable.

## 3. System Architecture

The platform follows a modular architecture separating request interpretation, planning, routing, execution, and infrastructure services.

### High-Level Workflow

```text
User Request
     |
     v
Chatbot Interface
     |
     v
Intent Analyzer (LLM)
     |
     v
Structured Intent (Pydantic)
     |
     v
Planner Agent
     |
     v
Router Agent
     |
     v
Specialized Agents
     |
     +-----------------------------+
     |             |               |
     v             v               v
  Training      Inference       Monitoring
     |             |               |
     v             v               v
  MLflow       Model Artifacts   Telemetry
     |
     v
Project Generation (RAG + LLM)
     |
     v
Human-in-the-Loop Review
     |
     v
Validation and Repair
     |
     v
Docker Execution
     |
     v
Runtime Validation
```

### Supporting Infrastructure

| Component | Purpose |
|---|---|
| MLflow | Experiment tracking and model artifact management |
| Apache Kafka | Event-driven telemetry ingestion and real-time inference |
| Langfuse | LLM observability |
| Docker | Containerized project execution |
| Kubernetes | Deployment configuration for infrastructure components |
| FastAPI | API generation and inference interfaces |

## 4. Real-Time Network Inference Pipeline

The real-time network inference subsystem uses an event-driven architecture.

```text
Network Telemetry
       |
       v
Kafka Producer
       |
       v
network-telemetry Topic
       |
       +----------------------+
       |                      |
       v                      v
Data Consumer          Inference Consumer
       |                      |
       v                      v
Dataset Persistence    Feature Extraction
                              |
                              v
                       Model Prediction
                              |
                              v
                    Latency / Confidence
                              |
                              v
                       Result Logging
```

The data and inference consumers use separate consumer groups, allowing each workflow to process the same topic independently.

## 5. Infrastructure and Deployment

The project includes Docker-based execution workflows and Kubernetes deployment configurations.

The Kubernetes manifests include:

- Apache Kafka StatefulSet using KRaft mode.
- Persistent storage configuration.
- Environment-based configuration through ConfigMaps.
- Dedicated deployment for the real-time inference consumer.

The documented Kafka configuration uses a single broker, and the inference consumer deployment specifies one replica. These manifests describe deployment configuration rather than a highly available production cluster.

## 6. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| LLM Integration | OpenAI-compatible API |
| AI Architecture | Multi-Agent Systems |
| Retrieval | RAG |
| Data Validation | Pydantic |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Experiment Tracking | MLflow |
| LLM Observability | Langfuse |
| Event Streaming | Apache Kafka |
| API Development | FastAPI |
| Containerization | Docker |
| Orchestration | Kubernetes |

## 7. Engineering Challenges

The architecture addresses several practical AI Engineering challenges:

- Translating natural-language requests into structured execution tasks.
- Coordinating specialized agents through deterministic execution plans.
- Managing LLM-generated code and project structures.
- Integrating ML training and model artifact management.
- Supporting event-driven real-time inference.
- Protecting model artifacts during project generation and repair.
- Introducing human review before project execution.
- Observing LLM operations and ML workflows through dedicated tools.

## 8. Author's Contributions

My work within a Network Intelligence research environment focused on developing specialized AI agents and integrating them into a multi-agent MLOps architecture.

My contributions included:

- Development and integration of specialized AI agents.
- Implementation of intent analysis and workflow orchestration components.
- Prompt engineering for structured LLM-based task interpretation and project generation.
- Development of the Trainer Agent workflow.
- Integration of RAG into LLM-powered project generation.
- Integration of MLflow for experiment tracking and model artifact management.
- Integration of Langfuse for LLM observability.
- Implementation of Kafka-based telemetry ingestion and real-time inference components.
- Development of a Human-in-the-Loop checkpoint for generated project review.
- Contribution to Docker execution and Kubernetes deployment configurations.

## 9. Project Scope and Transparency

This repository is an anonymized technical portfolio case study.

It documents architectural concepts, engineering approaches, and selected technical contributions.

It does not publish proprietary source code, internal datasets, credentials, private prompts, or confidential infrastructure configurations.

Any public demonstrations or reference implementations are independently developed illustrative examples and are not the original internal implementation.

## 10. Author

**AI and Machine Learning Engineering**

Focus areas:

Multi-Agent Systems · LLM Applications · Machine Learning · MLOps · Real-Time Data Processing · AI Observability


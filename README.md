# AgentFlow

A comprehensive framework designed for testing, configuring, and monitoring complex multi-agent systems. AgentFlow integrates advanced features for LLM adapter integration, robust process discovery, detailed system monitoring, and custom agent interaction testing.

## Overview

AgentFlow provides the necessary tools to manage the lifecycle, performance, and behavior of distributed AI agents. It allows developers to establish reproducible testing pipelines, monitor system health, and configure complex agent interactions within a unified environment.

## Key Features

*   **Multi-Agent Testing:** Comprehensive suite for testing various agent types and runtime behaviors (`test_runtime.py`, `test_agent_type.py`, `smoke_test.py`).
*   **LLM Integration:** Adapters for integrating various Large Language Models, such as Gemini (`gemini_adapter.py`).
*   **Process Discovery:** Tools to discover, track, and monitor active processes and agent states (`process_discovery.py`, `system_info.py`).
*   **System Configuration:** Mechanisms for configuring server settings and managing system configurations (`server_configuration.py`, `system_info.py`).
*   **Semantic and Prompt Observation:** Features for observing agent prompts and utilizing semantic caching for improved context management (`prompt_observer.py`, `semantic_cache.py`).
*   **Agent Quorum and Rate Limiting:** Mechanisms to manage agent consensus and enforce rate limits on operations (`agent_quorum.py`, `b26_rate_limiting.py`).
*   **Custom Tool Testing:** Frameworks for testing custom tools and external interactions (`test_custom_tools.py`).

## Setup and Installation

### Prerequisites

*   Python 3.x
*   Required dependencies (details specified in `requirements.txt` if available)

### Installation

Clone the repository and set up the environment:

```bash
git clone https://github.com/thedungeater129/AgentFlow.git
cd AgentFlow

# Set up a virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Running Tests

The framework includes various testing modules. To run the core pipeline tests, execute:

```bash
python test_learn_pipeline.py
```

## Usage

AgentFlow is designed to be used by integrating custom scripts and configuration files to define agent behavior and monitoring targets.

1.  **Configuration:** Use configuration files (e.g., `woodglue_config.py`) to define system parameters and agent settings.
2.  **Discovery:** Utilize `process_discovery.py` and `system_info.py` to monitor the operational state of the running agents.
3.  **Testing:** Execute testing modules (e.g., `smoke_test.py`) to validate agent functionality and system integration.
4.  **Adaptation:** Implement LLM adapters (e.g., `gemini_adapter.py`) to connect agents to external models.

## Contributing

We welcome contributions to AgentFlow. Please read our [Contributing Guide](contributing_guide.py) for details on how to submit pull requests, report issues, and contribute to the framework.
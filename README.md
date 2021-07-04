# AgentContext-Stream

AgentContext-Stream is an application hub designed for managing complex agent interactions, processing contextual data streams efficiently, and regulating resource allocation across integrated systems. It serves as a unified interface for dynamic control over agent workflows and data processing streams.

## Overview

This repository serves as a central platform enabling the management and operational visualization of agent-related data. It handles the ingestion and processing of contextual data streams from agents, manages internal states (project context and resource stores), and exposes dynamic user interfaces for monitoring and configuration.

Key functionalities include:

*   **Context Management:** Tracking and processing complex contextual data streams using specialized utilities.
*   **Resource Allocation:** Regulating and tracking the allocation of system and agent resources.
*   **Agent Interaction Management:** Providing dynamic user interfaces (dashboards and panels) for managing agent interactions and configuration.
*   **API Services:** Providing backend services for handling contextual data and operational information.

## Installation and Setup

To set up and run the AgentContext-Stream application, ensure you have the necessary dependencies.

### Prerequisites

*   Node.js
*   Terraform CLI

### Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jsloprey198/AgentContext-Stream.git
    cd AgentContext-Stream
    ```

2.  **Infrastructure Setup (Terraform):**
    For provisioning cloud infrastructure associated with this application, navigate to the root directory and use the Terraform files:
    ```bash
    cd terraform
    terraform init
    # Use terraform_plan to review the deployment plan
    terraform_plan
    # Apply the configuration
    # terraform apply
    ```

3.  **Application Setup:**
    The application and front-end components rely on a standard build system configuration. Use Vite to manage the front-end compilation:
    ```bash
    npm install
    # (further dependency steps may be defined in vite_config.ts)
    ```

## Development Guide

Detailed instructions for contributing to the core systems and plugin development are found in:

*   `plugin_development_guide`: Guidelines for developing agent plugins.

## Core System Structure

The application is divided into core services, management utilities, testing suites, and the frontend client:

*   **`src/`:** Contains the backend services, core business logic, context management, and utility functions.
    *   `src/core/`: Holds centralized management logic, including project context, broadcast models, and resource management stores.
    *   `src/utils/`: Contains operational parsing tools and stream chunking logic.
    *   `src/api/`: Endpoints for service operations (e.g., web language packs service).
*   **`frontend/`:** Contains the dynamic user interface components for monitoring and interaction.
*   **`tests/`:** Holds comprehensive test suites covering data flows, connection initiation, and OAuth flows for ensuring operational stability.
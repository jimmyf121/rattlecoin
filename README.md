# rattlecoin

A modular system for distributed coordination, ensuring state synchronization and secure agent communication across a cluster.

rattlecoin provides the foundational architecture for managing and coordinating distributed entities. It focuses on decentralized state synchronization using distributed consensus protocols and secure communication mechanisms, enabling a reliable and scalable distributed cluster environment.

## Features

*   **Distributed State Synchronization:** Implements core protocols (like Raft with checkpointing and encoding) to ensure all cluster agents maintain synchronized state.
*   **Cluster Coordination:** Manages critical cluster infrastructure, including cluster IP allocation and geofence registration.
*   **Secure Agent Communication:** Facilitates secure communication between agents via specialized network components and proxies.
*   **Modular Agent System:** Supports agent-specific features such as memory tools, impersonation, and data storage through modular agent files.
*   **Database Management:** Includes methods for session storage and SQL parsing for persistent data operations.
*   **Network Services:** Contains sophisticated networking modules, including socket management, DNS expansion, and proxy handling.
*   **Operational Core:** Includes comprehensive design documentation and logic for managing operational state, migration, and automated execution tools.

## Installation

This project is designed as a modular system, primarily leveraging the Rust ecosystem for core distribution and communication logic.

### Prerequisites

*   Rust toolchain (required for compiling core services).
*   Basic familiarity with distributed systems concepts.

### Setup Instructions

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jimmyf121/rattlecoin.git
    cd rattlecoin
    ```

2.  **Configure Environment (If necessary):**
    Read and configure the system parameters in the TOML configuration files:
    *   `zero_native.toml` (System configuration)
    *   `supabase_config.toml` (Service dependency configurations)
    *   `rules_manifest.toml` (Cluster coordination rules)

3.  **Build Dependencies (Rust):**
    The project dependencies are defined by `pyproject.toml`. Install the required dependencies and build the core binaries:
    ```bash
    cargo build
    ```

4.  **Deploy Agents/Services:**
    Follow the documentation to initiate cluster nodes and agents, utilizing the core Rust services defined in the `src/` directory.

## Architecture Overview

The system is organized into several modules governing the coordination, networking, and specific features of distributed agents.

### Core Components (src/core/)

These modules handle the fundamental distributed operations and system state management.

*   **Raft and Checkpointing:** Logic for distributed consensus (`raft_codec.rs`) and state preservation (`checkpoint_manager.rs`).
*   **Cluster Management:** Tools for managing network addressing (`cluster_ip_allocator.rs`) and geographical boundaries (`geofence_registry.rs`).
*   **Design & Planning:** Documents defining the system architecture (`design_document.rs`) and implemented feature specifications (`feature_design.rs`).
*   **Session & Storage:** Management of distributed data persistence and session states (`session_store.rs`).

### Network and Agent Modules (src/network/, src/agent/)

These files manage inter-node communication, proxy forwarding, and specific agent functionalities.

*   **Networking:** Handles low-level and managed network communications (`socket_manager.rs`, `dns_expansion.rs`, `proxy.rs`).
*   **Agent Stores:** Logic specific to agent interactions and data persistence (`impersonation_store.rs`, `store_agent_memory_tool.rs`).

### Utility and Operational Modules (src/utils/, src/)

Provides support functions, utility parsing, and specialized system logic, including:

*   String and configuration utilities (`word_expansion.rs`, `shell_value.rs`).
*   Data interpretation (`chord_parser.rs`, `sql_parser.rs`).
*   Command and lifecycle runner (`command.rs`, `ctl_runner.rs`).
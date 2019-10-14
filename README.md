# Orchestrator-Core

A distributed system engine for managing complex pipelines through robust environment policies, data state management, routing, and consensus mechanisms.

Orchestrator-Core serves as the fundamental backbone for coordinating distributed operations, ensuring data integrity across various services, and managing dynamic execution flow using resilient network communication and defined consensus protocols (e.g., Raft).

## Features

Orchestrator-Core is designed to handle highly complex, distributed workflows by integrating powerful algorithms and centralized control mechanisms:

**Distributed Consensus & State Management:**
*   **Raft Node Operations:** Implements core logic for distributed consensus necessary to maintain a consistent system state.
*   **Shared State Management:** Features a centralized system (`core/shared_state.rs`, `core/repo_state.rs`, `core/glean_state.rs`) ensuring that all pipeline executions and system states are atomic and consistent.
*   **Migration Recovery:** Provides methods for robust state migration and recovery, crucial for handling distributed system maintenance and updates.

**Dynamic Routing & Execution:**
*   **Dynamic Route Manager:** Facilitates adaptive routing of execution pipelines based on实时 configuration and environment constraints.
*   **Execution Pipeline:** Manages the end-to-end flow of task execution, guided by defined data transformations and routing rules.
*   **Machine Learning Components:** Incorporates intelligent state-based processing (`lloyd_kmeans.rs`) utilized for efficient grouping and resource allocation.

**Data Layer & Persistence:**
*   **Key-Value Caching (KV Cache):** Provides an efficient layer for transient data operations and fast access management (`db/kv_cache.rs`).
*   **Database Schema Management:** Manages the foundational structure and definitions for all system data storage (`database_schema.json`).

**System Services & API:**
*   **Metrics & Monitoring:** Provides centralized mechanisms for reporting system performance and health via a metrics server (`core/metrics_server.rs`).
*   **API Endpoints:** Includes interfaces for external service interaction, such as administrative authentication (`api/admin_auth_controller.rs`) and service providers (e.g., `api/openai_provider.rs`).

**Networking & Communication:**
*   **Session Management:** Handles secure and managed communication links for distributed components (`network/session_manager.rs`, `network/connection_handler.rs`).
*   **Traffic Control:** Implements connection and message handling utilities (`network/muxer_killq.rs`).

## Architecture Overview

The core of the system is structured around the separation of concerns between Core Orchestration, State Management, Data Handling, and Networking.

### Core Orchestration Module
This module contains the high-level logical flows and distributed governance mechanisms:
*   `core/dynamic_route_manager.rs`: Controls the execution pathways.
*   `core/raft_node_operations.rs`: Manages distributed consensus.
*   `core/event_types.rs`: Defines system events and reactions.
*   `core/shard_design.rs`: Implements advanced data layout design (`shuck_ast_design.rs`).
*   `core/metrics_server.rs`: Exposes runtime performance telemetry.

### State & Data Module
This module focuses on how data is persisted, managed, and tracked:
*   `core/shared_state.rs`: Coordinates the system-wide internal state.
*   `core/repo_state.rs`: Tracks the overall status and fidelity of the repository/project state.
*   `db/kv_cache.rs`: Manages high-speed data storage and retrieval.
*   Files like `database_schema.json` ensure the rigid definition of persistence layers.

### Utility & Interfacing Module
Provides foundational functionalities used across the entire system, handling logging, metrics preparation, utilities, and system behavior modification:
*   Functions like time-series analytics (`timeseries_materialize_scan.rs`) and various utility functions (`percentage_calc.rs`, `anchor_utils.rs`).
*   Audit logging (`utils/audit_log_entry.rs`).
*   User interface presentation elements for debugging (`utils/printer_impl.rs`).

## Installation

Due to the nature of the core engine structure, installation requires a specialized environment configuration.

1.  **Prerequisites:** Ensure you have a compatible compiler (C, Rust environment, etc.) and dependency management tools installed.
2.  **Build System:** The core features depend heavily on distributed algorithms and external API integrations; ensure necessary libraries are linked correctly.
3.  **Compilation:** Dependencies defined in `package_json` and compiled via the standard toolchain. Running tests (accessible via modules like `tests/main_test.rs`) is recommended to validate state recovery and routing protocols.
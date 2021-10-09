# Hardware-Weaver

**A framework for architecting and verifying platform drivers based on low-level memory fabric and hardware trusted execution technology.**

Hardware-Weaver provides a comprehensive, modular framework designed to manage, map, and verify system drivers and critical hardware interactions at the lowest level. It establishes a coherent structure for understanding and communicating with underlying hardware fabrics, memory systems, and Trusted Execution Environments (TEAs), bridging the gap between complex physical architecture and high-level system logic.

## ✨ Features

*   **Hardware Abstraction (HWA):** Defines interfaces for interacting directly with various hardware components, including specific device peripherals and GPU architectures.
*   **Memory Fabric Management:** Includes components for allocating, managing, and reporting on complex memory structures, optimizing data throughput.
*   **Trusted Execution Integration:** Supports the integration and verification of capabilities provided by hardware Trusted Execution Technology (e.g., TPM-based security contexts).
*   **System and Kernel Interaction:** Provides modules for working with system internals, kernel migration manager, memory allocation schemes (NVA0BD, GAP), and system type definitions.
*   **Driver Verification System:** Contains testing utilities for architectural verification, including performance event testing (`uvm_perf_events_test.c`).
*   **Core Definitions:** Provides centralized structures (`c_code`, `memory_fabric`, `property_store_interface`) for system constants, status, and configuration.
*   **Network Drivers:** Implements binding and management modules for various network bus and driver engines.

## ⚙️ Setup and Build

This framework relies on a precise configuration workflow for consistent testing and compilation, facilitated by the `.yaml` build definitions.

### Prerequisites

*   A C compiler environment (e.g., GCC, Clang).
*   Standard GNU build tools.
*   Target host architecture knowledge (assuming low-level/embedded context).

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/josephsmith682/Hardware-Weaver.git
    cd Hardware-Weaver
    ```

2.  **Configure Workflow:**
    The primary build pipeline and execution methods are defined in `build_workflow.yaml`. Review this file to configure desired build targets, memory types, and specific hardware dependencies before compilation.

3.  **Compile:**
    The core framework can be compiled by invoking the build workflow engine.
    ```bash
    ./build_workflow compile
    ```

4.  **Testing and Verification:**
    To verify the correctness of the platform driver architectural layout, execute the integration tests:
    ```bash
    ./build_workflow test --uvm_perf_events
    ```

## 🧩 Core Modules

The system is organized into core functional modules focusing on hardware, system primitives, and control plane integrity.

### `src/core/`
Central definitions, interfaces, and low-level state components. This module manages system configuration, memory fabric understanding, and core structural constraints.

*   `property_store_interface.h`: Interface definitions for system-specific property stores.
*   `memory_fabric.h`: Defines the abstractions for the low-level memory fabric and allocation strategies.
*   `csr.h`: Definitions related to Control and Status Registers and hardware configuration.
*   `implementation.c`: Contains the core logic linking hardware calls to software execution.

### `src/hw/`
Hardware interaction and device-specific definitions. This includes interfaces for proprietary bus interactions, memory control, and specific architecture models.

*   `fwtpm_io.h`: IO operations related to the Firmware TPM.
*   `hwproject_h.c`: Framework objects for managing hardware project configurations.
*   `gpu_architecture.c`: Defines mappings for understanding GPU and related compute architecture details.

### `src/system/`
Kernel and operating system environment interaction modules.

*   `kernel_mig_manager.c`: Logic and mechanisms for managing system/kernel transitions.
*   `tpm2_swtpm.c`: Drivers and interface protocols for interacting with the Trusted Platform Module settings.
*   `system_types.c`: Definitions for essential system types and structures used across the platform.
*   `oslogin_sshca.h`: Handles secure OS login and secure channel authentication protocols.

### `src/memory/`
Specific implementations dealing with memory mapping, allocation, and buffer management.

*   `gap_buffer.c`: Dynamic allocation and buffer management mechanisms.
*   `kmemsys_read_usable_fb_size.c`: Functions to determine available memory size and workable frame buffers.
*   `nva0bd_alloc_parameters.c`: Defines and manages specific memory address space allocated via NoVA0BD schemes.

### Usage Notes

**Note:** Due to the heavily platform-specific nature of these files, configuration values and dependencies must be correctly handled according to the definitions within the `build_workflow.yaml` file. All hardware abstractions documented herein assume a verified lower system context established by a core reference to `src/core/memory_fabric.h`.
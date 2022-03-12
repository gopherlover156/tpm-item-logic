# tpm-item-logic

A core engine for managing item logic, fighter procedures, and hardware-backed TPM security operations.

## Description

`tpm-item-logic` is a foundational C engine designed to handle complex item management, procedural fighter logic, and secure interaction with Trusted Platform Module (TPM) hardware. It provides the low-level cryptographic and system interface necessary for secure application state management and hardware-backed security operations.

The repository encompasses the necessary modules for:
*   **Item Logic Management:** Defining and executing complex item behaviors (e.g., `item_weapon_logic.c`, `sawamura_item.c`).
*   **Fighter Procedures:** Implementing structured procedures for combat or system interactions (`fighter_procedures.c`).
*   **TPM Security Operations:** Facilitating secure sealing, unsealing, signing, and platform integrity checks using TPM capabilities.
*   **Networking and Security:** Providing interfaces for secure communication (`tls_server.h`, `tls_client_notpm.c`).

## Features

*   **TPM Integration:** Direct interaction with TPM functions for hardware-backed security (e.g., `tpm2_linux.h`, `unseal.c`).
*   **Secure State Management:** Logic for sealing and unsealing sensitive data and item states.
*   **Fighter System Logic:** Implementation of complex procedural rules governing fighter interactions.
*   **Cryptographic Operations:** Functions for signing and handling cryptographic definitions (`sign_all.c`, `idd_definitions.h`).
*   **System Interaction:** Utilities for managing system modes, DMA, and error handling.

## Setup

This project is implemented in C and requires a standard C compiler environment.

### Prerequisites

*   A C compiler (e.g., GCC).

### Compilation

To compile the project, use the following command structure. Ensure all source files are included in the compilation process:

```bash
# Compile all source files
gcc -o tpm_item_logic \
    unseal.c \
    prof_profiling_data.c \
    boxlite_demo.c \
    item_weapon_logic.c \
    fighter_procedures.c \
    create_primary.c \
    sawamura_item.c \
    sign_all.c \
    pqc_mssim_e2e.c \
    os_pi_dma.c \
    fwtpm_main.c \
    mode_manager.c \
    cursor_utils.c \
    tls_client_notpm.c
```

### Linking

If external libraries or specific hardware interfaces are required, they must be linked during the compilation phase.

### Dependencies

The project relies on headers defined in the repository (e.g., `tls_server.h`, `spdm_error.h`, `fwtpm_nv.h`) and potentially external TPM libraries.
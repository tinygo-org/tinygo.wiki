# TinyGo and Security

These are a few ways that we could evaluate TinyGo from a secure computing perspective.

## Use cases

- Trusted execution environment (TEE) - https://en.wikipedia.org/wiki/Trusted_execution_environment

- Hardware security module (HSM) - https://en.wikipedia.org/wiki/Hardware_security_module

- Host firmware in conventional rack-mounted servers (x86-64, ARM) - https://en.wikipedia.org/wiki/Open-source_firmware

- Baseboard management controller (BMC) firmware - https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface#Baseboard_management_controller

- Mixed-criticality systems - https://en.wikipedia.org/wiki/Mixed_criticality

## Evaluations

- Where does TinyGo use unsafe? Could we reduce use of unsafe?

- What is the state of the TinyGo runtime? How likely is it that the memory allocator, GC, handlings of stacks, or scheduler contains bugs that have a security impact?

- What is the state of the TinyGo compiler toolchain? Especially glue between the official Go compiler frontend, and the LLVM backend.

- What is the state of TinyGo supply chain security? How wide and deep is the dependency tree?

- Possible guidelines for ensuring a secure development lifecycle

- Signed software releases, key generation, and key access/handling.

- Bug bounty program

# Product Mission

> Last Updated: 2026-04-01
> Version: 1.0.0

## Pitch

This project is an AI-driven HPC software lifecycle manager that helps HPC sysadmins and researchers install, configure, and document software on supercomputing clusters by using a multi-agent LLM system trained on site-specific hardware, documentation, and build history — eliminating the expert knowledge barrier of traditional HPC package managers.

## Users

### Primary Customers

- **HPC Sysadmins**: Responsible for cluster-wide software installs, modulefiles, and documentation
- **HPC Researchers**: Need software in their home directory or via sysadmin tickets

### User Personas

**HPC Sysadmin** (30-55 years old)
- **Role:** Systems Administrator, HPC Specialist
- **Context:** Manages a multi-node HPC cluster at a research institution; responsible for software stack, Slurm, modulefiles, and user support
- **Pain Points:** Every cluster has unique quirks; build failures are cryptic; writing modulefiles is tedious; documentation is inconsistent
- **Goals:** Install software quickly and correctly, generate proper modulefiles, maintain consistent documentation, reduce support tickets

**HPC Researcher** (25-45 years old)
- **Role:** Graduate student, postdoc, or faculty researcher
- **Context:** Needs specific software (e.g., CUDA-aware PyTorch, custom MPI builds) to run experiments; limited sysadmin knowledge
- **Pain Points:** Doesn't know if software should go in home dir or needs a sysadmin; can't configure builds for site-specific hardware
- **Goals:** Get the software they need running with minimal friction, understand where and how to install it

## The Problem

### Expert Knowledge Lock-in

Traditional HPC package managers (Spack, EasyBuild, mamba) require deep knowledge of compiler flags, MPI variants, CUDA versions, and site-specific paths. A single misconfiguration causes cryptic failures. This knowledge lives in the heads of a few senior sysadmins and is rarely documented.

**Our Solution:** A locally fine-tuned LLM that has ingested the site's actual hardware specs, working build scripts, and documentation — so the system knows the right flags, paths, and quirks for *this* cluster.

### No Site-Specific Adaptation

Generic package managers treat every cluster the same. They don't know your InfiniBand topology, your specific GPU model, your compiler versions, or your local storage layout.

**Our Solution:** A hardware scanner that captures every node's specs and a knowledge ingestion pipeline that trains the model on your site's actual configurations.

### Inconsistent Documentation and Modulefiles

Manually written modulefiles and install docs are inconsistent, incomplete, or missing entirely. Users can't discover or use software effectively.

**Our Solution:** A dedicated LMOD Agent and Documentation Agent that automatically generate modulefiles and usage docs as part of every install workflow.

### Barrier Between Researchers and Software

Researchers don't know whether to self-install or open a ticket. Sysadmins get tickets that lack necessary information to act on.

**Our Solution:** (Phase 2) An intelligent request portal that evaluates the software request and either guides the user through a self-install or generates a complete, actionable ticket for the sysadmin.

## Differentiators

### Site-Specific Intelligence
Unlike Spack or EasyBuild, this system is fine-tuned on your institution's actual hardware configurations, working scripts, and documentation. It doesn't guess — it knows your cluster's quirks.

### End-to-End Automation
Unlike individual tools that handle one part of the problem, this system handles the full lifecycle: planning, building, modulefile generation, documentation, and validation — as a coordinated multi-agent pipeline.

### Institutional Portability
The same tool can be deployed at any HPC site by running the knowledge ingestion pipeline against that site's data. One tool, many clusters.

## Key Features

### Core Features

- **Multi-Agent Install Pipeline:** Coordinated Planning, Coding, LMOD, Documentation, and Validation agents that hand off work via a shared filesystem
- **Hardware Scanner:** Scans all cluster nodes to capture CPU, GPU, FPGA, InfiniBand topology, and hostnames; run on-demand or on schedule
- **Knowledge Ingestion Pipeline:** Sysadmin-run tool that ingests wiki docs, working build scripts, modulefiles, and Slurm scripts to train/RAG-feed the local LLM
- **Slurm Integration:** Automatically submits build jobs to appropriate compute nodes when GPU, FPGA, or large builds are required
- **LMOD Modulefile Generation:** Generates modulefiles from institutional template, extended by the LLM as needed
- **Dual Install Contexts:** Supports both cluster-wide installs (as `software` user) and user home directory installs with appropriate path handling

### Platform & Integration Features

- **Pluggable LLM Backend:** OpenAI-compatible API; defaults to local DGX Spark inference server, configurable per site
- **Pluggable Ticket System:** Generates structured ticket templates with configurable ticket URL and system (ServiceNow initially, extensible)
- **Site Configuration System:** All institution-specific settings (paths, cluster name, ticket URL, LLM endpoint) in a single config file
- **Phase 2 Request Portal:** Web UI + REST API in Docker; evaluates software requests and recommends home directory install vs. sysadmin ticket based on licensing, GPU requirements, multi-user need, and storage

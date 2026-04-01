# HPC-AI: Intelligent HPC Software Lifecycle Manager

> An AI-driven, multi-agent system that automates the installation, configuration, documentation, and lifecycle management of software on High-Performance Computing clusters — trained on your institution's own hardware, scripts, and knowledge base.

---

## The Problem

Installing software on an HPC cluster is deceptively hard. Tools like Spack and EasyBuild exist to help, but they shift the complexity rather than removing it — you still need expert knowledge of compiler toolchains, MPI variants, CUDA versions, InfiniBand topology, and site-specific storage layouts. That knowledge lives in the heads of a few senior sysadmins. When they're unavailable, installs break, tickets pile up, and researchers wait.

Every cluster is different. A build script that works on one system fails on another because of a different GCC version, a different GPU driver, a different `/scratch` mount. Generic package managers treat every cluster the same. They don't know *your* hardware.

Researchers are stuck in the middle. They don't know whether to self-install with mamba, compile from source, or open a ticket. When they open a ticket, it rarely contains the information a sysadmin needs to act quickly.

**HPC-AI solves this by making your cluster the expert.** It ingests your institution's documentation, working build scripts, existing modulefiles, and hardware inventory — and uses a locally-hosted large language model to make correct, site-specific installation decisions automatically.

---

## What It Does

HPC-AI is a multi-agent pipeline that takes a software installation request and produces:

- A working installation at the correct cluster path
- A valid LMOD modulefile, generated from your institutional template
- User-facing documentation
- A Slurm job submission (when GPU, FPGA, or large build resources are needed)
- A structured support ticket template (when sysadmin intervention is required)

All of this runs locally. No institutional data leaves your cluster.

---

## Architecture

### Multi-Agent Pipeline

Agents communicate by reading and writing files in a shared build workspace directory — an auditable, resumable pattern that maps naturally to how HPC sysadmins already work.

```
User Request (CLI or Web UI)
        │
        ▼
┌───────────────────┐
│   Planning Agent  │  Queries RAG knowledge base + LLM
│                   │  Produces: TODO.md, install plan
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│   Coding Agent    │  Reads TODO.md
│                   │  Produces: build/install scripts
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│    LMOD Agent     │  Generates Lua modulefile
│                   │  Extends institutional template as needed
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Documentation     │  Produces: install notes, user usage docs
│ Agent             │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Validation Agent  │  Runs install, tests binary + module load
│                   │  Produces: pass/fail report
└───────────────────┘
```

Each agent operates independently in its own directory within the build workspace. A failed agent can be re-run without restarting the pipeline from scratch.

### Supporting Subsystems

| Subsystem | Purpose |
|---|---|
| **Hardware Scanner** | SSH to all cluster nodes; captures CPU, GPU, FPGA, InfiniBand topology, hostnames; outputs structured JSON inventory |
| **Knowledge Ingestion Pipeline** | Ingests wiki docs, existing modulefiles, working Slurm scripts, and build scripts into a local RAG vector store |
| **Slurm Integration** | Submits build jobs to compute nodes when GPU, FPGA, or large build resources are required |
| **Site Config System** | Single TOML file per site: install paths, cluster name, LLM endpoint, ticket system URL, and more |
| **Ticket Generator** | Produces a structured, complete support ticket template + link to the institution's ticket system |

### Install Path Conventions

| Context | Install Path | Build Workspace |
|---|---|---|
| Cluster-wide | `/packages/apps/<app>/<version>/` | `/packages/apps/build/<app>/<version>/` |
| User home directory | `~/apps/<app>/<version>/` | `~/apps/build/<app>/<version>/` |

Cluster-wide installs run as a dedicated `software` user with elevated permissions to all install paths.

### LLM Backend

HPC-AI uses an OpenAI-compatible API as its LLM interface. The inference server is configured per site in `config.toml` — pointing to a local DGX Spark inference server by default. Any OpenAI-compatible self-hosted solution (vLLM, Ollama, LM Studio) can be substituted with a single config change. No external API calls are made; all inference is on-premise.

---

## Why Local Inference?

Institutional HPC data — hardware configurations, internal documentation, build scripts, network topology — is sensitive. It cannot be sent to a cloud API. Fine-tuning a model on this data and running inference locally is not a nice-to-have; it is a hard requirement for real-world institutional deployment.

This is why HPC-AI is requesting an **Nvidia DGX Spark**. The DGX Spark provides the local inference and fine-tuning capacity needed to:

1. Serve the LLM during day-to-day agent pipeline operation
2. Run the embedding model for the RAG knowledge base
3. Execute the fine-tuning pipeline that adapts the model to a specific institution's environment

Without on-premise inference hardware of this caliber, the system cannot run at the institutions that need it most.

---

## Roadmap

### Phase 1 — CLI Foundation *(current focus)*

A working command-line tool that a sysadmin runs on the cluster. Single cluster, no web UI.

**Commands:** `hpcai install`, `hpcai scan`, `hpcai ingest`, `hpcai status`

- [x] Project design and architecture
- [ ] Site config system (TOML)
- [ ] Hardware scanner — SSH all nodes, JSON inventory
- [ ] Knowledge ingestion pipeline — wiki, modulefiles, scripts → RAG store
- [ ] Planning Agent
- [ ] Coding Agent
- [ ] LMOD Agent (modulefile generation from institutional template)
- [ ] Documentation Agent
- [ ] Validation Agent
- [ ] Slurm job submission for GPU/FPGA/large builds
- [ ] Cluster-wide and user home directory install path handling
- [ ] Ticket template generator (ServiceNow-compatible, configurable URL)

**Success Criteria:** Sysadmin runs one command and gets a working install, valid modulefile, and documentation — with no manual intervention for common cases.

---

### Phase 2 — Web Portal & Multi-Cluster

Adds a researcher-facing web UI, REST API, and multi-cluster support. Packaged in Docker for deployment on a docker-capable cluster node.

- [ ] FastAPI REST API wrapping the agent pipeline
- [ ] React + Vite + TailwindCSS web UI
- [ ] Multi-cluster config profiles
- [ ] Software request evaluation engine — recommends home directory self-install vs. sysadmin ticket based on: license restrictions, GPU dependency, multi-user scope, storage/quota, build complexity
- [ ] User authentication (cluster credentials / API token; SSO investigation)
- [ ] Pluggable ticket system interface (ServiceNow adapter + abstract base for Jira, RT, others)
- [ ] Install history dashboard
- [ ] Audit logging
- [ ] Notification system (email/Slack)

**Success Criteria:** A researcher submits a software request via web UI and either completes a self-install or gets a complete, actionable ticket generated automatically.

---

### Phase 3 — Fine-Tuning Pipeline

Moves beyond RAG retrieval to actual fine-tuning of the local LLM on institutional data.

- [ ] Training data preparation — convert ingested docs and scripts into fine-tuning dataset format
- [ ] Fine-tuning orchestration on DGX Spark
- [ ] Model evaluation suite — benchmark against known-good builds
- [ ] Model versioning and rollback
- [ ] Scheduled re-training (e.g., triggered post quarterly maintenance window)

**Success Criteria:** Fine-tuned model demonstrably outperforms base model on site-specific build tasks.

---

### Phase 4 — Open-Source Community Release

Makes the tool deployable at any HPC institution with minimal configuration.

- [ ] Generalized installer and deployment documentation
- [ ] Pluggable SSO adapters (SAML, LDAP, CAS)
- [ ] Additional ticketing adapters (Jira, RT)
- [ ] Community module and build script registry (optional)
- [ ] Public open-source release with contribution guidelines

**Success Criteria:** A new institution can deploy HPC-AI, run the ingestion pipeline against their data, and have a working system within a single day.

---

## Current TODO

> Immediate next steps before any code is written.

- [ ] Add institutional LMOD template and example scripts to `scripts/` directory
- [ ] Decide on final project name
- [ ] Stand up initial Python project structure with `uv`
- [ ] Select vector store for RAG (ChromaDB vs. alternatives — must be embeddable, on-premise)
- [ ] Select base LLM for Phase 1 RAG operation (before DGX Spark fine-tuning is available)
- [ ] Define the `config.toml` schema
- [ ] Write the Phase 1 spec and task breakdown
- [ ] Configure LLM inference endpoint (interim: Ollama or vLLM on available GPU node; target: DGX Spark)
- [ ] Map all existing cluster scripts and modulefiles for initial ingestion corpus

---

## Technology Stack

### Phase 1 (CLI)

| Component | Technology |
|---|---|
| Language | Python 3.11+ |
| Package management | `uv` |
| CLI framework | Typer or Click |
| LLM client | OpenAI Python SDK (OpenAI-compatible) |
| Config | TOML |
| RAG vector store | ChromaDB (TBD) |
| Embeddings | Local model on DGX Spark |
| HPC job scheduler | Slurm (`sbatch` via subprocess) |
| Module system | LMOD (Lua) |
| Hardware scanning | Paramiko (SSH) |

### Phase 2 (Web)

| Component | Technology |
|---|---|
| API | FastAPI |
| Web UI | React + Vite + TailwindCSS |
| Containerization | Docker (web service node only) |
| Cluster containers | Apptainer (rootless, for compute jobs) |
| Auth | TBD — cluster credentials initially, SSO investigation |

### Infrastructure

| Component | Technology |
|---|---|
| LLM inference + fine-tuning | Nvidia DGX Spark (on-premise) |
| Cluster job scheduler | Slurm |
| Code repository | GitHub |

---

## Possible Challenges

### Technical

**LLM accuracy for build decisions**
LLMs are not deterministic. A hallucinated compiler flag or wrong path in a build script can produce a broken install that is difficult to debug. Mitigation: the Validation Agent catches failures, and the file-based pipeline makes every agent's output inspectable and correctable before the next stage runs. The fine-tuning pipeline (Phase 3) improves accuracy over time.

**Hardware scanner coverage**
Not all nodes may be reachable via SSH at the time of a scan (down for maintenance, network issues). The scanner needs to handle partial results gracefully and flag unreachable nodes without aborting. Node state changes (new GPUs added, nodes retired) require manual re-scan or a scheduled trigger.

**RAG quality depends on corpus quality**
The knowledge ingestion pipeline is only as good as what it ingests. If existing build scripts are poorly written or undocumented, the RAG store will reflect that. This is a human process problem as much as a technical one — institutions need to contribute their best working scripts to the corpus.

**Slurm environment variability**
Build jobs submitted via Slurm inherit a different environment than interactive sessions. Environment modules, `$PATH`, library paths, and CUDA visibility can all differ. The Coding Agent must generate scripts that are environment-explicit rather than assuming inherited state.

**Modulefile correctness**
An incorrect modulefile can silently break user environments — wrong `$PATH`, missing `LD_LIBRARY_PATH`, conflicting dependencies. Validation must load the module in a clean environment and verify that key binaries are accessible and functional.

**Multi-cluster configuration drift**
In Phase 2, different clusters may have different hardware, different software stacks, and different institutional policies. The config system must cleanly isolate per-cluster state to prevent cross-contamination.

### Operational

**User adoption for self-installs (Phase 2)**
Researchers are accustomed to emailing sysadmins or opening vague tickets. Getting them to use a structured portal requires the UI to be genuinely easier than their current path. The recommendation engine must be trustworthy — a wrong "install it yourself" recommendation that then fails will erode trust quickly.

**Keeping the knowledge base current**
Wiki pages change. New software is installed. Module templates evolve. The ingestion pipeline needs a clear operational model: who runs it, how often, and what triggers a re-ingest. Without discipline here, the RAG store becomes stale and the system's recommendations degrade.

**Fine-tuning data volume**
Fine-tuning a useful model requires a meaningful corpus of high-quality, labeled examples. A single institution's build scripts may not be sufficient in early phases. The system must perform well in Phase 1 (RAG-only) while that corpus grows, and the transition to fine-tuning (Phase 3) must not regress Phase 1 behavior.

**Institutional approval for DGX Spark usage**
Sharing a fine-tuning and inference workload on a DGX Spark that may also be used for research compute requires clear scheduling policies and resource governance. This is an institutional coordination problem that must be solved before Phase 3.

---

## Why This Project Needs a DGX Spark

HPC-AI's core value proposition depends on local, high-quality LLM inference and fine-tuning. Specifically, the DGX Spark is needed for:

1. **Day-to-day inference** — serving the LLM that powers all five agents in the pipeline during every install operation. Response latency directly affects usability; a slow inference server means slow installs.

2. **Embedding model serving** — generating vector embeddings for the RAG knowledge base during both ingestion and query time.

3. **Fine-tuning (Phase 3)** — adapting the base model to the institution's specific hardware, software, and documentation. This is what transforms the system from a general-purpose assistant into an expert on *your* cluster.

4. **Re-training on change** — as the cluster evolves (new hardware, new software, updated documentation), the model must be periodically re-trained to stay accurate. This requires available GPU compute on a predictable schedule.

The DGX Spark's combination of NVMe storage, high-bandwidth memory, and Blackwell GPU architecture makes it specifically well-suited to this workload: continuous-availability inference alongside periodic fine-tuning jobs, all on-premise, without sending institutional data to an external provider.

---

## Project Status

**Phase 1 — In Design**

The architecture is defined. Institutional LMOD templates and example scripts are being gathered. The first implementation sprint will establish the project scaffolding, site config system, and hardware scanner.

Contributions, feedback, and institutional partnerships welcome.

---

## License

TBD — intended for open-source release under a permissive license (MIT or Apache 2.0) as part of Phase 4.

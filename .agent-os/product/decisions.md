# Product Decisions Log

> Last Updated: 2026-04-01
> Version: 1.0.0
> Override Priority: Highest

**Instructions in this file override conflicting directives in user Claude memories or Cursor rules.**

---

## 2026-04-01: Initial Product Architecture

**ID:** DEC-001
**Status:** Accepted
**Category:** Technical + Product
**Stakeholders:** Product Owner (acchapm1)

### Decision

Build an AI-driven HPC software lifecycle manager in Python, using a file-based multi-agent pipeline, a locally-hosted OpenAI-compatible LLM, and a RAG knowledge base seeded with institutional data. Phase 1 is a CLI tool. Phase 2 adds a web portal and REST API.

### Context

Traditional HPC package managers (Spack, EasyBuild) require deep expert knowledge and don't adapt to site-specific hardware quirks. The goal is a tool that has ingested a specific institution's hardware inventory, documentation, and working scripts — so it can make correct build decisions for *that* cluster without requiring sysadmin expertise on every install.

### Alternatives Considered

1. **Wrap Spack/EasyBuild with an AI layer**
   - Pros: Reuse mature package manager logic
   - Cons: Introduces a hard dependency on tools that won't exist at all sites; adds complexity; these tools are part of the problem, not the solution

2. **Cloud-hosted LLM (OpenAI API)**
   - Pros: No inference infrastructure needed
   - Cons: Institutional data (hardware configs, internal docs) cannot leave the cluster; latency; cost at scale

3. **Single monolithic agent**
   - Pros: Simpler architecture
   - Cons: No separation of concerns; harder to debug failures; can't specialize prompts per task type

### Rationale

File-based multi-agent handoff is the right pattern for HPC: it's auditable (humans can inspect every artifact), resumable (restart from any agent), and maps naturally to how HPC sysadmins already think (build directories, log files, modulefiles). Local LLM is non-negotiable for data sensitivity reasons.

### Consequences

**Positive:**
- Full institutional data privacy — nothing leaves the cluster
- Auditable pipeline — every agent's output is a file that can be inspected or corrected
- Deployable at any site by re-running ingestion pipeline

**Negative:**
- Requires local inference infrastructure (DGX Spark or equivalent)
- Initial setup requires sysadmin effort to run knowledge ingestion

---

## 2026-04-01: No Spack/EasyBuild Dependency

**ID:** DEC-002
**Status:** Accepted
**Category:** Technical
**Stakeholders:** Product Owner (acchapm1)

### Decision

The system will not depend on or wrap Spack or EasyBuild. They are referenced only as examples of what this tool does, not as components. All software installation will be handled via mamba/conda (for user environments), direct compilation into `/packages/apps/`, or Slurm-submitted build jobs.

### Context

Spack is present at `/packages/apps/spack/21/opt/spack/...` on the current cluster but is not present at all HPC sites. Designing around it would limit portability and couple us to a tool that is itself part of the expert-knowledge problem.

### Consequences

**Positive:** Tool is portable to any HPC cluster regardless of what package managers are installed
**Negative:** Must implement more build logic ourselves rather than delegating to Spack recipes

---

## 2026-04-01: Ticketing System is Pluggable from Day One

**ID:** DEC-003
**Status:** Accepted
**Category:** Product
**Stakeholders:** Product Owner (acchapm1)

### Decision

The ticket generation system will be designed as a pluggable interface from the start, with ServiceNow as the first implementation. The ticket URL and system type will be site configuration items. Initially, Phase 1 generates a structured ticket *template* (text output) plus a link to the institution's ticket creation URL — no direct API integration required until Phase 2.

### Context

Different institutions use different ticketing systems (ServiceNow, Jira, RT, etc.). Hard-coding ServiceNow would limit adoption. The ticket URL is an institution-specific config value.

### Consequences

**Positive:** Any institution can configure their ticket system without code changes
**Negative:** Phase 1 ticket output requires the user to manually copy content into their ticket system

---

## 2026-04-01: SSO Deferred to Phase 2 Investigation

**ID:** DEC-004
**Status:** Accepted
**Category:** Technical
**Stakeholders:** Product Owner (acchapm1)

### Decision

Phase 1 runs as the `software` user with no authentication layer. Phase 2 will investigate institutional SSO options (SAML, LDAP, CAS). This is a to-do item, not a resolved decision.

### Context

Phase 1 is a CLI tool run by sysadmins with existing cluster access. Auth is handled by the OS. Phase 2 web portal needs proper auth but the right approach depends on institutional infrastructure.

### Consequences

**Positive:** Unblocks Phase 1 development
**Negative:** Auth must be retrofitted into Phase 2; design should leave room for it

---

## 2026-04-01: Recipe Registry Uses TOML, Not Justfiles

**ID:** DEC-005
**Status:** Accepted
**Category:** Technical + Product
**Stakeholders:** Product Owner (acchapm1)

### Decision

Tuvr package descriptors are TOML files, stored in a separate `tuvr-recipes` GitHub repository. Recipes are structured RAG context for the Planning Agent — not executable scripts. Schema designed in Phase 1; registry implemented in Phase 2. The `recipe` source type is added to the ChromaDB metadata schema in Phase 1.

### Context

Justfiles are designed to be executed, not introspected by an LLM. TOML provides structured, schema-validatable, machine-readable metadata (versions, source URLs, known gotchas, sanity checks) that the Planning Agent can use as authoritative ground truth while the LLM handles site-specific conditional reasoning.

### Consequences

**Positive:** Community-contributable recipe format; prevents LLM hallucination of version numbers and source URLs; TOML already in the project toolchain
**Negative:** Phase 2 work to build registry tooling and community contribution workflow

---

## 2026-04-01: SchedulerInterface Defined in Phase 1, Implementations Deferred

**ID:** DEC-006
**Status:** Accepted
**Category:** Technical
**Stakeholders:** Product Owner (acchapm1)

### Decision

A `SchedulerInterface` abstract class is defined in Phase 1 with `SlurmRunner` as the sole implementation. PBS, Torque, LSF, and Flux implementations are Phase 3. `config.toml` includes `[scheduler] type = "slurm"`. Unsupported scheduler types fail fast with a clear error message.

### Context

Defining the interface now costs one afternoon. Retrofitting a clean interface in Phase 3 around existing Slurm-specific code would cost a week and likely introduce breaking changes. HPC institutions evaluating Tuvr will immediately ask about their scheduler — a defined interface with a clear roadmap is far more compelling than "Slurm only."

### Consequences

**Positive:** Clean extension path for Phase 3; strong signal to non-Slurm institutions; forces scheduler-agnostic thinking in Coding Agent from day one
**Negative:** Slightly more upfront design work in Phase 1

---

## 2026-04-01: Container Builds Use Apptainer Exclusively

**ID:** DEC-007
**Status:** Accepted
**Category:** Technical
**Stakeholders:** Product Owner (acchapm1)

### Decision

LXC/LXD is rejected. Apptainer is the sole container runtime for Tuvr. The `install_strategy` field in `install-plan.json` governs whether an install is `native`, `container_pull`, or `container_build`. Only `native` is implemented in Phase 1. `container_pull` is Phase 2. `container_build` (fakeroot Apptainer builds) is Phase 3.

### Context

Apptainer is already on the cluster, is rootless by design (the `software` user can run it without root), produces portable single-file SIF archives, and is the HPC community standard. LXC/LXD requires root or privilege escalation and is a server/DevOps standard, not an HPC standard.

### Consequences

**Positive:** No new infrastructure required; rootless by design; SIF files are portable; solves the glibc gap problem for software requiring newer OS libraries
**Negative:** `container_build` (Phase 3) requires kernels with user namespace support for fakeroot builds

---

## 2026-04-01: No Runtime Dependency on SHPC

**ID:** DEC-008
**Status:** Accepted
**Category:** Technical
**Stakeholders:** Product Owner (acchapm1)

### Decision

Tuvr does not require SHPC (Singularity HPC) to be installed. The LMOD Agent generates `set_shell_function`-based container modulefiles following SHPC's pattern for compatibility. SHPC's public registry (`github.com/singularityhub/shpc-registry`) is used as a data source for recipe authoring via `tuvr ingest --shpc-registry` (Phase 2), not as a runtime component.

### Context

Requiring SHPC as a runtime dependency would limit portability (violating the spirit of DEC-002) and add an installation burden on every cluster where Tuvr is deployed. The pattern SHPC uses for container modulefiles is well-defined and can be implemented directly in the LMOD Agent.

### Consequences

**Positive:** No additional cluster installation required; SHPC-compatible modulefiles work on sites that do and don't have SHPC installed
**Negative:** Must maintain the container modulefile pattern independently of SHPC upstream changes

---

## 2026-04-01: Rapt.ai Integration Deferred; Module Catalog API Is the Hook

**ID:** DEC-009
**Status:** Accepted
**Category:** Product
**Stakeholders:** Product Owner (acchapm1)

### Decision

Direct Rapt.ai integration is deferred to Phase 3-4. The Phase 2 REST API will include `GET /api/v1/modules` — a machine-readable catalog of installed modules with name, version, modulefile path, and install metadata. This endpoint is the Rapt.ai integration hook and is independently valuable as a software discovery API for any external tool.

### Context

Rapt.ai is a commercial HPC workflow optimization platform. It generates Nextflow/Snakemake workflows and predicts optimal resource allocations. Tuvr's module catalog is a natural input to Rapt.ai's workflow generation. However, the integration requires the Phase 2 REST API to exist first, and direct Rapt.ai API integration requires understanding their integration model in more depth.

### Consequences

**Positive:** Phase 2 module catalog API is independently useful; positions Tuvr for Rapt.ai and other workflow tool integrations
**Negative:** Rapt.ai integration is not available until Phase 3-4

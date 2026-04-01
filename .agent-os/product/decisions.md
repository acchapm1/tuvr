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

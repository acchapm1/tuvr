# Product Roadmap

> Last Updated: 2026-04-01
> Version: 1.0.0
> Status: Planning

## Phase 1: CLI Foundation (Core Pipeline)

**Goal:** A working CLI tool that a sysadmin can run on the cluster to install cluster-wide software end-to-end, including modulefile and documentation generation.
**Success Criteria:** Sysadmin runs one command, gets a working install at the correct path, a valid LMOD modulefile, and generated documentation — with no manual intervention for common cases.

### Must-Have Features

- [ ] Project scaffolding and site config system (TOML) `S`
- [ ] Hardware scanner — SSH all nodes, capture CPU/GPU/FPGA/IB/hostnames, output JSON inventory `M`
- [ ] Knowledge ingestion pipeline — ingest wiki docs, modulefiles, Slurm scripts, build scripts into RAG store `L`
- [ ] Planning Agent — takes software name/version/requirements, queries RAG + LLM, produces `TODO.md` `M`
- [ ] Coding Agent — reads `TODO.md`, writes install/build scripts, places them in build workspace `M`
- [ ] LMOD Agent — generates modulefile from institutional template, extended by LLM as needed `M`
- [ ] Documentation Agent — generates install notes and user-facing usage docs `S`
- [ ] Validation Agent — runs install, checks binary/module loads, reports pass/fail `M`
- [ ] Slurm integration — submit build jobs to compute nodes when GPU/FPGA/large build needed `M`
- [ ] Cluster-wide install path handling (`/packages/apps/`, `/packages/apps/build/`) `S`
- [ ] User home directory install path handling (`~/apps/`, `~/apps/build/`) `S`
- [ ] CLI interface (Typer/Click) with commands: `install`, `scan`, `ingest`, `status` `S`
- [ ] Ticket template generator — structured ServiceNow-compatible output with configurable URL `S`

### Dependencies

- LLM inference endpoint available (DGX Spark or compatible)
- SSH access from tool host to all compute nodes for scanner
- `software` user credentials and path permissions configured
- LMOD template and example scripts provided (in `scripts/` directory)

---

## Phase 2: Multi-Cluster & User Portal

**Goal:** Extend to support multiple clusters from a single tool instance, and add a web portal for researchers to self-serve or generate sysadmin tickets.
**Success Criteria:** A researcher submits a software request via web UI; the system either guides them through a home directory install or generates a complete ServiceNow ticket. Sysadmins can manage multiple clusters from one interface.

### Must-Have Features

- [ ] Multi-cluster config — named cluster profiles with independent paths, LLM endpoints, hardware inventories `M`
- [ ] FastAPI REST API wrapping the agent pipeline `M`
- [ ] React + Vite + TailwindCSS web UI `L`
- [ ] Software request evaluation logic — home dir vs. sysadmin ticket recommendation engine `M`
  - Factors: license restrictions, GPU dependency, multi-user need, storage/quota, build complexity
- [ ] User authentication — initial: cluster username/password or API token; SSO investigation `M`
- [ ] Pluggable ticket system — ServiceNow adapter + abstract interface for other systems `M`
- [ ] Docker packaging for web service node deployment `S`
- [ ] Audit logging — who requested what installs, outcomes `S`

### Should-Have Features

- [ ] Web UI dashboard — active installs, history, cluster status `M`
- [ ] Notification system — email/Slack on install completion or ticket creation `S`
- [ ] Mamba/conda environment creation support for researcher self-installs `M`

### Dependencies

- Phase 1 complete and stable
- Docker-capable node available on cluster
- Ticket system URL and API credentials from institution

---

## Phase 3: Fine-Tuning Pipeline

**Goal:** Move beyond RAG to actual fine-tuning of the local LLM on institutional data, improving accuracy for site-specific build decisions.
**Success Criteria:** Fine-tuned model outperforms base model on institution-specific build tasks; pipeline can be re-run when hardware/software environment changes.

### Must-Have Features

- [ ] Training data preparation pipeline — convert ingested docs/scripts into fine-tuning dataset format `L`
- [ ] Fine-tuning orchestration on DGX Spark `XL`
- [ ] Model evaluation suite — benchmark against known-good builds `M`
- [ ] Model versioning and rollback `S`
- [ ] Scheduled re-training trigger (e.g., post quarterly maintenance) `S`

### Dependencies

- DGX Spark available and configured
- Sufficient institutional data ingested (Phase 1 pipeline mature)

---

## Phase 4: Ecosystem & Community

**Goal:** Make the tool deployable at any HPC institution with minimal configuration.
**Success Criteria:** Another institution can deploy the tool, run the ingestion pipeline against their data, and have a working system within one day.

### Must-Have Features

- [ ] Generalized deployment documentation and installer `M`
- [ ] Pluggable SSO adapters (SAML, LDAP, CAS) `L`
- [ ] Additional ticketing system adapters (Jira, RT, others) `M`
- [ ] Community modulefile and build script sharing (optional registry) `XL`
- [ ] Public open-source release with contribution guidelines `S`

### Dependencies

- Phase 2 stable and running in production at origin institution
- At least one beta partner institution for validation

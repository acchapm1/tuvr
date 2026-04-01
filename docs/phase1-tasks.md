# Spec Tasks

These are the tasks to be completed for the spec detailed in @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md

> Created: 2026-04-01
> Status: Ready for Implementation

## Tasks

- [ ] 1. Project scaffolding and site config system
  - [ ] 1.1 Initialize Python project with `uv` in the `tuvr/` repo directory (`pyproject.toml`, package structure, entry point)
  - [ ] 1.2 Write tests for `TuvrConfig` — loading, validation, env var resolution, CLI flag override
  - [ ] 1.3 Implement `config.py` — TOML loader, dataclasses for all config sections, resolution order; include `[scheduler] type` field
  - [ ] 1.4 Create annotated `config.toml.example` covering all settings including superseded `createmodule/config.json` values
  - [ ] 1.5 Implement `cli.py` stub — Typer app with `install`, `scan`, `ingest`, `status` commands (no logic yet, just structure); include `--resume` flag on `install`
  - [ ] 1.6 Add `scripts/slurm/epilog.sh` example telemetry script to repo
  - [ ] 1.7 Verify all config tests pass

- [ ] 2. LLM client and RAG store
  - [ ] 2.1 Write tests for `TuvrLLM` — correct prompt construction, mocked API calls, error handling
  - [ ] 2.2 Write tests for `RAGStore` — ingest, upsert, query, filter by source type (including `recipe` type)
  - [ ] 2.3 Implement `llm.py` — `TuvrLLM` wrapping OpenAI SDK with config-driven endpoint
  - [ ] 2.4 Implement `rag.py` — `RAGStore` wrapping ChromaDB with metadata schema; source types: `modulefile`, `build_script`, `slurm_script`, `documentation`, `recipe`
  - [ ] 2.5 Verify all LLM and RAG tests pass

- [ ] 3. Knowledge ingestion pipeline
  - [ ] 3.1 Write tests for `KnowledgeIngestor` — type detection, recursion, upsert, skip unsupported
  - [ ] 3.2 Implement `ingest.py` — `KnowledgeIngestor` with source type detection and chunking strategy
  - [ ] 3.3 Wire `tuvr ingest` CLI command to `KnowledgeIngestor`
  - [ ] 3.4 Create ingestion fixtures: sample modulefile, build script, slurm script, markdown doc
  - [ ] 3.5 Verify all ingestion tests pass

- [ ] 4. Hardware scanner
  - [ ] 4.1 Write tests for `HardwareScanner` — node parsing, unreachable handling, inventory JSON schema
  - [ ] 4.2 Implement `scanner.py` — Paramiko SSH, command runners for lscpu/nvidia-smi/ibstat/lspci/meminfo
  - [ ] 4.3 Implement `write_inventory()` with summary block
  - [ ] 4.4 Wire `tuvr scan` CLI command to `HardwareScanner`
  - [ ] 4.5 Verify all scanner tests pass

- [ ] 5. SchedulerInterface, BaseAgent, and pipeline orchestrator
  - [ ] 5.1 Write tests for `BaseAgent` — state file read/write, is_complete, workspace file operations
  - [ ] 5.2 Write tests for `InstallPipeline` — full run, resume (--resume flag), stop on failure, status
  - [ ] 5.3 Write tests for `SlurmRunner` — submit, poll, wait, get_output, unsupported scheduler type fails fast
  - [ ] 5.4 Implement `scheduler.py` — `SchedulerInterface` abstract class + `SlurmRunner` implementation; config-driven `scheduler.type`
  - [ ] 5.5 Implement `agents/base.py` — `BaseAgent` with workspace management and state tracking
  - [ ] 5.6 Implement `pipeline.py` — `InstallPipeline` orchestrating agent sequence with resume logic
  - [ ] 5.7 Verify all scheduler, base agent, and pipeline tests pass

- [ ] 6. Planning Agent
  - [ ] 6.1 Write tests for `PlanningAgent` — valid output artifacts, Slurm flag logic, sysadmin review flag
  - [ ] 6.2 Design system prompt for Planning Agent (cluster context + RAG injection + structured JSON output spec)
  - [ ] 6.3 Implement `agents/planning.py` — RAG query, LLM call, `TODO.md` and `install-plan.json` generation
  - [ ] 6.4 Verify all Planning Agent tests pass

- [ ] 7. Coding Agent
  - [ ] 7.1 Write tests for `CodingAgent` — mamba path, compile path, Slurm script generation, absolute paths, clean environment isolation
  - [ ] 7.2 Design system prompt for Coding Agent (install plan + hardware context + script requirements)
  - [ ] 7.3 Implement `agents/coding.py` — reads `install-plan.json`, generates `install.sh` (always starts with `module purge && module load [explicit_deps]`) and optionally `build.slurm` via `SchedulerInterface`
  - [ ] 7.4 Verify all Coding Agent tests pass

- [ ] 8. LMOD Agent
  - [ ] 8.1 Write tests for `LmodAgent` — template reading, placeholder replacement, auto-detected PATH/LIB/INCLUDE from file-tree walk, dependency loading, output path
  - [ ] 8.2 Design system prompt for LMOD Agent (template + installed file tree + install plan → complete modulefile)
  - [ ] 8.3 Implement `agents/lmod.py` — template read from config path; walk installed prefix tree to detect `bin/`, `lib/`, `lib64/`, `include/`, `share/man/` and auto-generate `prepend_path` directives; LLM fills remaining sections; writes `.lua` to modulefile output dir
  - [ ] 8.4 Verify all LMOD Agent tests pass

- [ ] 9. Documentation and Validation Agents
  - [ ] 9.1 Write tests for `DocumentationAgent` — INSTALL.md and USAGE.md content and location
  - [ ] 9.2 Write tests for `ValidationAgent` — pass/fail logic, clean environment module load, `sanity_check_paths`/`sanity_check_commands` from install plan, `build.log` artifact, validation-report.json schema
  - [ ] 9.3 Implement `agents/docs.py` — generates INSTALL.md and USAGE.md from install plan
  - [ ] 9.4 Implement `agents/validation.py` — runs `sanity_check_paths` and `sanity_check_commands` from `install-plan.json`; clean-env module load; writes `build.log` and `validation-report.json`
  - [ ] 9.5 Verify all Documentation and Validation Agent tests pass

- [ ] 10. Ticket generator and CLI wiring
  - [ ] 10.1 Write tests for ticket template output — required fields, configurable URL, correct trigger conditions
  - [ ] 10.2 Implement `ticket.py` — structured template generation with config-driven ticket URL
  - [ ] 10.3 Wire all pipeline stages into `tuvr install` CLI command with Rich output formatting
  - [ ] 10.4 Implement `tuvr status` command — reads workspace state files and formats as table
  - [ ] 10.5 Run full integration test suite
  - [ ] 10.6 Verify all tests pass

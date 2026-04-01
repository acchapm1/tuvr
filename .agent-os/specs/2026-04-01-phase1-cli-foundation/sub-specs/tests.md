# Tests Specification

This is the tests coverage details for the spec detailed in @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md

> Created: 2026-04-01
> Version: 1.0.0

## Test Strategy

All LLM calls and SSH connections are mocked in unit and integration tests — tests must run on a developer machine with no cluster access and no live LLM endpoint. Fixture files in `tests/fixtures/` provide realistic sample data (modulefiles, build scripts, inventory JSON, install plans).

---

## Unit Tests

### `TuvrConfig` (`tests/unit/test_config.py`)
- Loads valid `config.toml` and returns correct dataclass values
- Raises clear error on missing required fields
- Resolves config file from `$TUVR_CONFIG` env var
- Resolves config file from `~/.config/tuvr/config.toml` default path
- `--config` CLI flag overrides all other paths

### `TuvrLLM` (`tests/unit/test_llm.py`)
- `complete()` sends correct system + user prompt to mocked OpenAI client
- `complete_with_context()` injects RAG chunks into system prompt before sending
- Raises `TuvrLLMError` on API failure with meaningful message
- Uses `base_url`, `model`, and `api_key` from config (not hardcoded)

### `RAGStore` (`tests/unit/test_rag.py`)
- `ingest()` splits file into chunks and stores with correct metadata
- `ingest()` upserts on re-ingest of same file (no duplicates)
- `query()` returns top-n results as list of strings
- `query()` filter by `source_type` returns only matching documents
- Empty store returns empty list on query (no exception)

### `KnowledgeIngestor` (`tests/unit/test_ingest.py`)
- Detects source type correctly: `.lua` → `modulefile`, `.sh` → `build_script`, `.slurm` → `slurm_script`, `.md`/`.html` → `documentation`
- Recurses into subdirectories when `recursive=True`
- Does not recurse when `recursive=False`
- Skips unsupported file types without error
- Returns correct `IngestResult` counts

### `HardwareScanner` (`tests/unit/test_scanner.py`)
- `scan_node()` parses mocked SSH output into correct `NodeSpec` fields
- `scan_node()` sets `status: unreachable` and captures error message on SSH timeout
- `scan_node()` handles node with no GPUs (empty list, not None)
- `scan_node()` handles node with no InfiniBand
- `write_inventory()` produces valid JSON matching schema in `database-schema.md`
- Summary counts (total, reachable, gpu_nodes) calculated correctly

### `SlurmRunner` (`tests/unit/test_slurm.py`)
- `submit()` calls `sbatch` with correct script path, captures job ID from stdout
- `poll()` parses `squeue` output to correct status values
- `wait_for_completion()` returns completed job after mocked polling loop
- `get_output()` reads correct log file path from job

### `BaseAgent` (`tests/unit/test_base_agent.py`)
- `is_complete()` returns True when `<agent>-state.json` exists with `status: completed`
- `is_complete()` returns False when state file missing
- `write_state()` writes correct JSON to workspace
- `read_workspace_file()` raises clear error if file does not exist
- `write_workspace_file()` creates file and intermediate directories

### Config JSON supersession (`tests/unit/test_config_migration.py`)
- `createmodule/config.json` settings are fully superseded — `output_dir`, `domain`, `module_template`, `privileged_users` all read from `config.toml`
- No code in the agents reads from `createmodule/config.json`

---

## Integration Tests

### Planning Agent (`tests/integration/test_planning_agent.py`)
- Given a mocked LLM response and populated RAG store, `PlanningAgent.run()` produces a valid `TODO.md` and `install-plan.json` in the workspace
- `install-plan.json` contains all required fields from schema
- `requires_slurm: true` set when features include `cuda` or `fpga`
- `requires_sysadmin_review: true` set for known license-restricted packages (fixture: matlab, ansys)
- Agent state written as `completed` on success
- Agent state written as `failed` with error detail on LLM exception

### Coding Agent (`tests/integration/test_coding_agent.py`)
- Given a valid `install-plan.json` with `install_type: mamba`, produces `install.sh` containing correct `mamba create` and `mamba install` commands
- Given `install_type: compile`, produces `install.sh` with correct `./configure`, `make`, `make install` sequence
- Generated scripts use absolute paths — no reliance on inherited shell state
- When `requires_slurm: true`, produces a `build.slurm` with correct `#SBATCH` directives

### LMOD Agent (`tests/integration/test_lmod_agent.py`)
- Reads template from path specified in config (mocked file read)
- Produces valid Lua modulefile with all `{{placeholders}}` replaced
- `prepend_path("PATH", ...)` included when `bin/` directory exists in install path
- `prepend_path("LD_LIBRARY_PATH", ...)` included when `lib/` or `lib64/` exists
- `prepend_path("CPATH", ...)` included when `include/` exists
- `load("dependency")` lines generated for each entry in `install-plan.json` `dependencies`
- Output file written to correct path: `<modulefile_output_dir>/<name>/<version>.lua`

### Documentation Agent (`tests/integration/test_docs_agent.py`)
- Produces `INSTALL.md` containing app name, version, install path, build path, date, and installing user
- Produces `USAGE.md` containing module load command and basic usage example

### Validation Agent (`tests/integration/test_validation_agent.py`)
- Sets `overall_status: pass` when all checks pass (mocked subprocess calls)
- Sets `overall_status: fail` when any check fails; includes which check and error detail
- Runs module load check in a clean environment (no pre-loaded modules)
- Writes `validation-report.json` matching schema regardless of pass/fail outcome

### InstallPipeline (`tests/integration/test_pipeline.py`)
- Full pipeline run with all agents mocked produces all expected artifacts in workspace
- Resume skips agents whose state files report `completed`
- Pipeline stops at first `failed` agent and reports which agent failed
- `status()` returns correct per-agent status from state files

### CLI (`tests/integration/test_cli.py`)
- `tuvr install pytorch 2.5.1 --cuda 12.4` invokes pipeline with correct `InstallRequest`
- `tuvr scan` invokes scanner and writes inventory to configured path
- `tuvr ingest /path/to/docs` invokes ingestor with correct source path
- `tuvr status pytorch 2.5.1` reads and formats workspace state files
- `--config` flag correctly overrides config path
- All commands print useful error message and exit non-zero on failure

---

## Mocking Requirements

- **OpenAI SDK** (`openai.OpenAI`): Mock `chat.completions.create()` to return fixture responses. Never make real API calls in tests.
- **Paramiko SSH** (`paramiko.SSHClient`): Mock `connect()`, `exec_command()`. Return fixture command outputs per hostname.
- **subprocess** (for `sbatch`, `squeue`, shell scripts): Mock with `pytest-mock`. Return fixture stdout/stderr and exit codes.
- **Filesystem paths** (`/packages/apps/`, `/packages/modulefiles/`): Use `tmp_path` pytest fixture — all tests write to temp directories, never to real cluster paths.
- **Module template path**: Fixture copy of `scripts/createmodule/module.tmpl` used when cluster template path is not accessible.

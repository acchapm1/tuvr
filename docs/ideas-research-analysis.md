# Tuvr Ideas Research Analysis

> Evaluated against: Tuvr Phase 1 spec, CLAUDE.md, product mission, tech-stack, roadmap, and decisions.md
> All 10 topics analyzed with Tuvr's specific architecture in mind.

---

## Executive Summary — Quick Verdict Table

| Topic | Recommendation | Phase |
|---|---|---|
| 1. Language: Python vs compiled | Stay Python; adopt uv bundling | Phase 1 (bundling) |
| 2. Recipe Registry (Justfile-inspired) | Adopt as TOML recipes, not Justfiles | Phase 2 (schema in Phase 1) |
| 3. Spack/EasyBuild concepts to borrow | Adopt specific concepts, not the tools | Phase 1 partial, Phase 2 |
| 4. TOML vs YAML | TOML confirmed — no change | Already decided |
| 5. Container-based builds + LMOD | Adopt — solves the glibc gap problem | Phase 2 |
| 6. SHPC integration | Adopt pattern not runtime dependency | Phase 2 |
| 7. Slurm prolog/epilog telemetry | Adopt — highest-novelty feature of Tuvr | Phase 2 |
| 8. Rapt.ai integration | Defer — build the API hook in Phase 2 | Phase 3-4 |
| 9. Scheduler abstraction (PBS/LSF) | Define interface Phase 1, implement Phase 3 | Interface Phase 1 |
| 10. LXC/LXD vs Apptainer for builds | Stay with Apptainer — no change | Phase 2 (with topic 5) |

---

## Topic 1: Language — Python vs Go/Rust/Zig

**Decision: STAY WITH PYTHON**

Three arguments all resolve to Python:

1. **HPC sysadmin familiarity** — sysadmins live in Python and Bash. When Tuvr generates a bad install plan, they need to read agent code. Go/Rust is an auditable black box.

2. **Deployment constraint already solved** — `uv` can bundle a portable CPython interpreter. The resulting artifact is a self-contained executable that does not require system Python.

3. **LLM/RAG library ecosystem is Python-only** — `openai` SDK, `chromadb`, `paramiko`, `typer`, `rich` are all Python-native. Rewriting HTTP clients and FFI bindings in Go/Rust would exceed any performance benefit within months.

**TUI note:** Python's `Textual` library (by makers of `rich`) is async-native, full widget system, excellent for HPC CLI tools.

**Phase 1 action:** Ensure `pyproject.toml` supports uv-bundled self-contained executable distribution.

---

## Topic 2: Recipe Registry (Justfile-Inspired)

**Decision: ADOPT — TOML recipes. Schema in Phase 1. Registry in Phase 2.**

Justfiles are wrong for this purpose — designed to be executed, not introspected by an LLM. TOML is the right format.

### Tuvr Package Descriptor format (`.toml`):

```toml
[package]
name = "pytorch"
description = "Open-source machine learning framework"
homepage = "https://pytorch.org"
license = "BSD-3-Clause"

[versions]
latest = "2.5.1"
available = ["2.5.1", "2.4.1", "2.3.0"]
lts = "2.4.1"

[source]
strategy = "pip"  # pip | conda | cmake | configure | meson | cargo | custom
pip_index = "https://download.pytorch.org/whl/torch_stable.html"
pip_package = "torch"

[variants]
cuda = ["11.8", "12.1", "12.4"]
cpu_only = true

[dependencies]
required = ["python>=3.9", "numpy"]
optional_cuda = ["cuda-toolkit", "cudnn"]

[build_notes]
notes = """
Always install with +cu suffix matching cluster CUDA version.
PyTorch 2.3+ requires glibc 2.17+.
torchvision version must match torch version exactly.
"""

[modulefile]
setenv = ["TORCH_HOME"]
prepend_path = ["bin", "lib", "lib/python3.11/site-packages"]
depends_on = ["cuda", "cudnn"]

[validation]
check_binaries = ["python -c 'import torch; print(torch.__version__)'"]
check_cuda = "python -c 'import torch; assert torch.cuda.is_available()'"
```

### How recipes interact with the LLM pipeline:
- Recipe is NOT a replacement for the LLM — it is structured RAG context
- Planning Agent queries ChromaDB — recipe content is ingested with metadata tag `recipe` (highest-priority source type)
- Recipe provides ground truth (versions, source URLs, known gotchas); LLM does site-specific reasoning on top

### Registry structure (second GitHub repo: `tuvr-recipes`):
```
tuvr-recipes/
  python-packages/pytorch.toml, tensorflow.toml, jax.toml
  compilers/gcc.toml, nvhpc.toml, oneapi.toml
  mpi/openmpi.toml, mpich.toml
  bioinformatics/gatk.toml, alphafold.toml
```

**Phase 1 action:** Add `recipe` as a valid source type in ChromaDB metadata schema.
**Phase 2 action:** Create `tuvr-recipes` repo. Implement `tuvr ingest --registry`.

---

## Topic 3: Spack and EasyBuild — What to Borrow

### From Spack — Adopt These Concepts

**1. File-tree walk for modulefile generation** — walk installed prefix tree to detect `bin/`, `lib/`, `lib64/`, `include/`, `share/man/` and auto-generate `prepend_path` directives. Do NOT rely on LLM to guess paths. *(Phase 1)*

**2. `sanity_check_paths` and `sanity_check_commands`** — explicit pass/fail criteria in `install-plan.json`:
```json
{
  "sanity_check_paths": {
    "files": ["bin/python", "lib/libpython3.11.so"],
    "dirs": ["lib/python3.11/site-packages"]
  },
  "sanity_check_commands": ["python --version", "python -c 'import torch'"]
}
```
*(Phase 1)*

**3. Clean environment isolation** — Coding Agent always generates `module purge && module load [explicit_deps]` at top of `install.sh`. *(Phase 1)*

**4. Build hash for multi-variant coexistence** — same package with different CUDA versions gets different directories. *(Phase 2)*
```
/packages/apps/pytorch/2.5.1-a3f7c821/   # CUDA 12.4 + OpenMPI
/packages/apps/pytorch/2.5.1-b9e2f441/   # CUDA 12.1 + MPICH
```

**5. Spec string format** — `tuvr install "pytorch@2.5.1+cuda cuda=12.4 mpi=openmpi"` *(Phase 2)*

**6. Toolchain abstraction** in `install-plan.json`:
```json
{
  "toolchain": {
    "compiler": "gcc@12.3.0",
    "mpi": "openmpi@4.1.6",
    "blas": "openblas@0.3.24"
  }
}
```
*(Phase 2)*

### From EasyBuild — Adopt These Concepts

- **Structured build logging** — `build.log` as first-class artifact *(Phase 1)*
- **Resume capability** — `tuvr install --resume` picks up from last completed agent *(Phase 1)*

### Tuvr's Advantages Over Both
- LLM eliminates expert knowledge barrier
- LLM parses build failures and provides natural-language explanations + suggested fixes
- Site-specific adaptation via hardware inventory + RAG
- Rich user-facing documentation (not afterthought)
- Automatic audit trail (TODO.md, install-plan.json, validation-report.json)

---

## Topic 4: TOML vs YAML

**Decision: CONFIRMED — TOML. No change.**

TOML avoids YAML's implicit type coercion gotchas (Norway problem, port number ambiguity), is the Python community standard (`pyproject.toml`, `ruff.toml`, `uv.toml`), and is easier for HPC sysadmins to debug.

---

## Topic 5: Container-Based Builds with LMOD Exposure

**Decision: ADOPT `container_pull` in Phase 2. Add `install_strategy` field to schema in Phase 1.**

### The Problem
Software requiring newer glibc, Ubuntu-native software, pre-built CUDA binaries linked against newer driver APIs — cannot run on older cluster OS.

### Container Module Pattern
Modulefile wraps `apptainer exec` transparently:
```lua
local sif    = "/packages/apps/gatk/4.5.0/gatk-4.5.0.sif"
local runner = "apptainer exec --bind /packages,/scratch,$HOME " .. sif .. " "
set_shell_function("gatk", runner .. "gatk $@", runner .. "gatk $*")
```
User runs `gatk --version` — transparent container execution.

### `install_strategy` in `install-plan.json`:
```json
{
  "install_strategy": "native",          // or "container_pull", "container_build"
  "container_image": "docker://broadinstitute/gatk:4.5.0",
  "sif_path": "/packages/apps/gatk/4.5.0/gatk-4.5.0.sif",
  "reason": "GATK 4.5.0 requires glibc 2.35; cluster OS has glibc 2.28"
}
```

**glibc gap detection:** Hardware inventory includes OS + glibc version. Planning Agent auto-detects mismatch and sets `container_pull` strategy.

**Phase 1 action:** Add `install_strategy` field to schema (only `native` implemented).
**Phase 2:** Implement `container_pull`.
**Phase 3:** Implement `container_build` (fakeroot Apptainer builds).

---

## Topic 6: SHPC Integration

**Decision: ADOPT Options B and C in Phase 2. No runtime dependency on SHPC.**

- **Option B:** LMOD Agent generates `set_shell_function`-based container modulefiles (SHPC-compatible pattern) without requiring SHPC installed
- **Option C:** SHPC's public registry (`github.com/singularityhub/shpc-registry`) as a data source for recipe authoring. Add `tuvr ingest --shpc-registry`.

Do NOT call SHPC as a subprocess — violates portability principle.

---

## Topic 7: Slurm Prolog/Epilog Telemetry

**Decision: ADOPT in Phase 2. Add example script to Phase 1 repo.**

**This is Tuvr's biggest differentiator** — no existing HPC package manager creates a feedback loop from actual job execution back into future install recommendations.

### Implementation (sacct-based, no root required):
```bash
tuvr telemetry ingest   # queries sacct, aggregates per-module statistics
tuvr telemetry report   # displays efficiency trends
```

### What the feedback enables:
- "Jobs using pytorch/2.5.1 average 73% GPU utilization — recommend enabling AMP"
- "BLAST/2.14.1 used with --num_threads=1 despite 32-core nodes — set OMP_NUM_THREADS in modulefile"
- "GATK jobs average 45 min runtime — reduce default walltime request from 8h to 2h"

**Phase 1 action:** Add `scripts/slurm/epilog.sh` example to repo.
**Phase 2 action:** Implement `tuvr telemetry ingest` and inject context into Planning Agent.

---

## Topic 8: Rapt.ai Integration

**Decision: DEFER to Phase 3-4. Build module catalog API endpoint in Phase 2.**

Rapt.ai is a commercial HPC workflow optimization platform (resource prediction, workflow generation, scheduler-agnostic targeting).

**Phase 2 integration hook:** `GET /api/v1/modules` — machine-readable catalog of installed modules. This is independently valuable and is the natural Rapt.ai integration point.

**Note on workflow abstraction:** Nextflow already has native executors for Slurm, PBS, LSF, SGE, Kubernetes — a single `nextflow.config` profiles section handles all schedulers. Tuvr just needs to generate correctly-configured Nextflow/Snakemake configs referencing site partitions from `config.toml`.

---

## Topic 9: Scheduler Abstraction

**Decision: Define `SchedulerInterface` in Phase 1. Implement PBS/LSF in Phase 3.**

Define the abstract interface now — costs one afternoon, prevents a week of Phase 3 retrofit:

```python
class SchedulerInterface(ABC):
    @abstractmethod
    def submit(self, script_path: Path, job_spec: JobSpec) -> str: ...
    @abstractmethod
    def poll(self, job_id: str) -> JobStatus: ...
    @abstractmethod
    def cancel(self, job_id: str) -> None: ...
    @abstractmethod
    def get_partitions(self) -> list[PartitionInfo]: ...
    @abstractmethod
    def generate_script_header(self, job_spec: JobSpec) -> str: ...
```

`generate_script_header()` is the critical abstraction — each scheduler translates `JobSpec` into `#SBATCH`, `#PBS`, `#BSUB` etc.

Config: `[scheduler] type = "slurm"  # slurm | pbs | torque | lsf | flux`

---

## Topic 10: LXC/LXD vs Apptainer

**Decision: STAY WITH APPTAINER. No change.**

- Apptainer already on cluster; LXD almost certainly not
- Apptainer rootless by design — `software` user can run it without root
- Apptainer SIF files are portable single-file archives — no daemon required
- HPC community standardized on Apptainer after Linux Foundation adoption in 2021
- LXD is server/DevOps standard, not HPC standard

---

## Phase 1 Spec Additions (Low Cost, High Value)

These are additive changes to the current Phase 1 spec:

1. **`SchedulerInterface` abstract class** — refactor `SlurmRunner` to implement it
2. **`install_strategy` field** in `install-plan.json` schema — `native | container_pull | container_build`
3. **`recipe` source type** in ChromaDB metadata schema
4. **File-tree walk** in LMOD Agent — auto-detect `bin/`, `lib/`, `include/` from prefix tree
5. **`sanity_check_paths` + `sanity_check_commands`** in `install-plan.json` and Validation Agent
6. **Clean environment isolation** — `module purge && module load` in all generated build scripts
7. **`scripts/slurm/epilog.sh`** — example telemetry script in repo
8. **`build.log`** as a Validation Agent output artifact
9. **`tuvr install --resume`** flag

---

## New Decisions for decisions.md

- **DEC-005:** Recipe Registry uses TOML, not Justfiles
- **DEC-006:** SchedulerInterface defined Phase 1, implementations deferred to Phase 3
- **DEC-007:** Container builds use Apptainer exclusively; `install_strategy` field governs approach
- **DEC-008:** No runtime dependency on SHPC; adopt pattern only
- **DEC-009:** Rapt.ai deferred to Phase 3-4; `GET /api/v1/modules` is the integration hook

---

## Key Insight

**The Slurm telemetry feedback loop is Tuvr's biggest differentiator.** No existing HPC package manager creates a feedback loop from actual job execution back into future install recommendations. Using `sacct` to aggregate per-module efficiency stats and inject that context into the Planning Agent makes Tuvr a living, learning system — not a one-time install tool. This should be emphasized in the product mission and Phase 4 open-source release story.

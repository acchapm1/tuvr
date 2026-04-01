# Database Schema

This is the database schema implementation for the spec detailed in @.agent-os/specs/2026-04-01-phase1-cli-foundation/spec.md

> Created: 2026-04-01
> Version: 1.0.0

## Overview

Phase 1 has no relational database. Persistence is handled by two mechanisms:

1. **ChromaDB** — vector store for RAG knowledge base (documents, scripts, modulefiles)
2. **JSON files** — structured state and inventory files on the filesystem

---

## ChromaDB Collections

ChromaDB stores documents as embedding vectors with metadata. No SQL schema — defined here as logical collections.

### Collection: `tuvr_knowledge`

The unified knowledge base queried by the Planning Agent.

| Field | Type | Description |
|---|---|---|
| `id` | string | SHA256 hash of `source_path` — enables upsert on re-ingest |
| `document` | string | Raw text content of the chunk |
| `source_type` | string | `modulefile`, `build_script`, `slurm_script`, `documentation` |
| `source_path` | string | Absolute path of the original file |
| `app_name` | string | Detected application name (empty if not detectable) |
| `date_ingested` | string | ISO 8601 timestamp |
| `cluster_name` | string | From `config.cluster.name` — supports future multi-cluster |

**Chunk strategy:** Files split at 512 tokens with 64-token overlap. Modulefiles and short scripts ingested as single chunks.

---

## JSON File Schemas

### `cluster-inventory.json`

Written by `tuvr scan`. Location: `config.paths.inventory`.

```json
{
  "cluster_name": "sol",
  "scan_timestamp": "2026-04-01T14:32:00Z",
  "scan_duration_sec": 47,
  "nodes": [
    {
      "hostname": "sol-gpu-001.asu.edu",
      "status": "reachable",
      "cpu": {
        "model": "Intel Xeon Gold 6338",
        "cores": 64,
        "threads": 128,
        "sockets": 2
      },
      "memory_gb": 512,
      "gpus": [
        {
          "model": "NVIDIA A100 80GB PCIe",
          "count": 4,
          "vram_gb": 80
        }
      ],
      "fpga": [],
      "infiniband": {
        "present": true,
        "port_rate": "HDR 200Gb/s",
        "ports": 1
      },
      "ip": "192.168.1.101"
    },
    {
      "hostname": "sol-cpu-042.asu.edu",
      "status": "unreachable",
      "error": "Connection timed out"
    }
  ],
  "summary": {
    "total_nodes": 120,
    "reachable": 118,
    "unreachable": 2,
    "gpu_nodes": 16,
    "fpga_nodes": 0,
    "total_gpus": 64
  }
}
```

### `install-plan.json`

Written by the Planning Agent. Location: build workspace.

```json
{
  "app_name": "pytorch",
  "version": "2.5.1",
  "requested_features": ["cuda=12.4"],
  "install_type": "mamba",
  "install_path": "/packages/apps/pytorch/2.5.1",
  "build_path": "/packages/apps/build/pytorch/2.5.1",
  "modulefile_path": "/packages/modulefiles/apps/pytorch/2.5.1.lua",
  "requires_gpu": true,
  "requires_slurm": true,
  "slurm_partition": "gpu",
  "slurm_gpus": 1,
  "slurm_time": "02:00:00",
  "dependencies": ["cuda/12.4", "cudnn/9.0"],
  "install_strategy": "native",
  "toolchain": {
    "compiler": "gcc@12.3.0",
    "mpi": "openmpi@4.1.6"
  },
  "sanity_check_paths": {
    "files": ["bin/python3", "lib/libpython3.11.so"],
    "dirs": ["lib/python3.11/site-packages"]
  },
  "sanity_check_commands": [
    "python3 --version",
    "python3 -c 'import torch; print(torch.__version__)'"
  ],
  "requires_sysadmin_review": false,
  "review_reason": null,
  "rag_sources_used": [
    "/packages/apps/build/tensorflow/2.14.0/install.sh",
    "/packages/modulefiles/apps/cuda/12.4.lua"
  ],
  "planned_by": "planning-agent",
  "planned_at": "2026-04-01T14:33:12Z"
}
```

### `validation-report.json`

Written by the Validation Agent. Location: build workspace.

```json
{
  "app_name": "pytorch",
  "version": "2.5.1",
  "validated_at": "2026-04-01T15:12:44Z",
  "overall_status": "pass",
  "checks": [
    {
      "check": "install_path_exists",
      "status": "pass",
      "detail": "/packages/apps/pytorch/2.5.1 exists"
    },
    {
      "check": "binary_executable",
      "status": "pass",
      "detail": "python3 found and executable at /packages/apps/pytorch/2.5.1/bin/python3"
    },
    {
      "check": "module_load",
      "status": "pass",
      "detail": "module load pytorch/2.5.1 succeeded in clean environment"
    },
    {
      "check": "import_test",
      "status": "pass",
      "detail": "python3 -c 'import torch; print(torch.__version__)' returned 2.5.1"
    },
    {
      "check": "cuda_available",
      "status": "pass",
      "detail": "torch.cuda.is_available() returned True on gpu node sol-gpu-001"
    }
  ],
  "warnings": [],
  "errors": []
}
```

### `<agent>-state.json`

Written by each agent on completion. Used by the pipeline to determine resume point.

```json
{
  "agent": "lmod",
  "status": "completed",
  "started_at": "2026-04-01T15:05:11Z",
  "completed_at": "2026-04-01T15:05:18Z",
  "artifacts_produced": [
    "pytorch-2.5.1.lua",
    "/packages/modulefiles/apps/pytorch/2.5.1.lua"
  ],
  "errors": []
}
```

Status values: `pending`, `in_progress`, `completed`, `failed`, `skipped`

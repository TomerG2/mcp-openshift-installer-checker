# Operator Requirements Check — Design Spec

## Problem

The feasibility checker only compares explicit resource requests from deployment YAMLs (CPU, memory, GPU) against cluster capacity. It does not account for:

1. **Required operators** that the application depends on (declared via `kind: Subscription` in repo YAMLs)
2. **Whether those operators are installed** on the target cluster
3. **Resource overhead** of installing missing operators (controllers + operands)
4. **Privilege and scope implications** of certain operators (e.g., ACM requires AWS IAM, manages external clusters)

This led to a false "PASS" for auto-darknoc, which requires 7+ operators (ACM, RHOAI, AMQ Streams, AAP, GitOps, Logging, GPU Operator) — none of which were installed on the target cluster.

### Root Cause: Targeted Scan Bug

`scanner.py:scan_cluster_targeted` only queries installed operators when `software_inferred` is non-empty. For auto-darknoc, `software_inferred` was `[]`, so operators were never scanned — the empty result was a scan skip, not an actual finding.

## Approach

**Approach B: Subscription Parsing + Operator Comparison + Static Resource Table + Warnings**

Parse operator requirements from repo YAMLs, compare against cluster state, estimate resource overhead via a static catalog, and surface privilege/scope warnings.

## Design

### 1. Subscription Extraction (repo side)

**File:** `src/requirements_extractor/extractor.py`

In the YAML parsing loop (both `check_feasibility_full` and `fetch_repo_content_only`), extract `kind: Subscription` resources alongside the existing CRD extraction. From each Subscription, capture:

- `spec.name` — OLM package name (e.g., `advanced-cluster-management`)
- `spec.channel` — update channel (e.g., `release-2.15`)
- `spec.source` — catalog source (e.g., `redhat-operators`)
- `spec.sourceNamespace`
- File path where found

Collected into `yaml_summary["required_operators"]` (parallel to existing `required_crds`).

### 2. Cluster Scanner Enhancements

**File:** `src/cluster_analyzer/scanner.py`

**A. Fix targeted scan condition.** `scan_cluster_targeted` must also scan operators/subscriptions when `required_operators` exists in requirements — not only when `software_inferred` is populated.

**B. Add `_scan_installed_subscriptions` method.** Query `oc get subscriptions.operators.coreos.com -A -o json` to get installed subscriptions with clean package names. Returns list of dicts:

```python
{
    "name": "amq-streams",           # metadata.name
    "package": "amq-streams",        # spec.name (package name)
    "channel": "stable",             # spec.channel
    "state": "AtLatestKnown",        # status.state
    "installed_csv": "amq-streams.v2.7.0-0"  # status.installedCSV
}
```

Requires adding `subscriptions.operators.coreos.com` to `_validate_command_args` allowed resources.

`scan_cluster` and `scan_cluster_targeted` return this data under a new `subscriptions` key alongside the existing `operators` key.

### 3. Operator Catalog

**File (new):** `src/cluster_checker/operator_catalog.py`

Static dictionary keyed by OLM package name. Each entry:

```python
{
    "display_name": "Human-readable name",
    "estimated_cpu": "8",
    "estimated_memory": "16Gi",
    "warnings": ["..."],
}
```

Initial catalog:

| Package Name | Display Name | Est. CPU | Est. Memory | Warnings |
|---|---|---|---|---|
| `advanced-cluster-management` | ACM | 8 | 16Gi | AWS IAM, manages external clusters, dedicated cluster recommended |
| `rhods-operator` | OpenShift AI | 4 | 8Gi | — |
| `amq-streams` | AMQ Streams (Kafka) | 2 | 4Gi | — |
| `ansible-automation-platform-operator` | AAP | 4 | 8Gi | — |
| `openshift-gitops-operator` | OpenShift GitOps | 1 | 2Gi | ArgoCD gets cluster-admin access |
| `cluster-logging` | OpenShift Logging | 2 | 4Gi | — |
| `gpu-operator-certified` | NVIDIA GPU Operator | 1 | 2Gi | Requires GPU-capable nodes |
| `serverless-operator` | OpenShift Serverless | 2 | 4Gi | — |
| `servicemeshoperator` | OpenShift Service Mesh | 2 | 4Gi | — |
| `nfd` | Node Feature Discovery | 1 | 1Gi | — |

Estimates are conservative, including key operands (not just the controller pod). Operators not in the catalog are still flagged as missing, with "resource overhead unknown" messaging.

### 4. Feasibility Checker — Operator Comparison

**File:** `src/cluster_checker/feasibility.py`

New `_check_operators` method called from `check_feasibility` after existing hardware checks. Three responsibilities:

**A. Required vs. Installed.** Match required operators (from repo Subscriptions) against installed subscriptions (from cluster) by package name.
- Installed → `reasons_pass`
- Missing → `reasons_fail`

**B. Resource overhead estimation.** For each missing operator with a catalog entry, sum estimated CPU/memory. Surface as a `warning` with total: "Installing N missing operators will consume approximately X CPU and Y memory."

**C. Privilege/scope warnings.** For each required operator (installed or not) with catalog warnings, surface as `warnings` in the feasibility result.

**Why warnings for B and C (not failures):** Resource estimates are approximate and privilege concerns are context-dependent. Missing operators themselves are failures (the app won't run), but resource/privilege implications are warnings for human evaluation.

### 5. Files Changed

| File | Change |
|---|---|
| `src/requirements_extractor/extractor.py` | Subscription extraction in YAML loop, attach to `yaml_summary["required_operators"]` |
| `src/cluster_analyzer/scanner.py` | Fix targeted scan condition, add `_scan_installed_subscriptions`, update allowed commands |
| `src/cluster_checker/feasibility.py` | New `_check_operators` method |
| `src/cluster_checker/operator_catalog.py` | **New file** — static operator catalog |

### 6. Files NOT Changed

| File | Reason |
|---|---|
| `main.py` | MCP tool definitions unchanged — same three tools, same signatures |
| `src/requirements_extractor/models/requirements.py` | `FeasibilityCheck` model already has `reasons_pass`/`reasons_fail`/`warnings` — sufficient |
| `src/requirements_extractor/utils/resource_comparisons.py` | No new comparison logic needed |

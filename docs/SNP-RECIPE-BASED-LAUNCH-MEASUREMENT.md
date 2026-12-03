# SNP Launch Measurement from Recipes (Option 1)

The expected SEV-SNP launch measurement is calculated at attestation time. It is calculated from an **allowed value recipe** published per release and a **boot recipe** chosen by the workload owner. 

## 1. Overview

### Summary

The SNP launch measurement combines OVMF, the kernel, initrd, command line, vCPU count and guest CPU signature into one digest. Every combination of these gives a different digest, so one Kata release maps to many valid measurements, and precomputing and storing all of them does not scale.

This approach stores recipes instead of measurements:

- For each release, the reference-values repo publishes one allowed value recipe, `snp-recipe.json`. It holds the fixed inputs that every deployment of the release shares (OVMF, kernel, initrd, command line, VMM type, guest features). It also lists the allowed values for the inputs that vary per deployment (vCPU count, guest CPU model).
- The reference publisher registers that recipe in RVPS under a profile name.
- When launching a workload, the owner puts a boot recipe in init-data. The boot recipe names the profile and picks one allowed value for each varying input. Its hash is bound into the SNP report as `HOST_DATA`.
- At attestation, the AS reads the boot recipe and asks RVPS for the expected measurement. RVPS checks the boot recipe against the profile's recipe and calculates exactly one launch digest. The AS compares it with the measurement in the authenticated report and passes attestation only if they match.

The SNP verifier only authenticates the evidence and does not calculate anything. Only the digest for the configuration actually deployed is ever calculated.

### Components

The design splits the work three ways:

| Component | Change |
|---|---|
| reference-values repo | New SNP measurement that publishes one JSON file, `snp-recipe.json` (the allowed value recipe) |
| RVPS | Stores recipes by profile. Calculates the launch measurement for a boot recipe |
| Attestation Service | Reads the boot recipe from init-data, asks RVPS for the expected measurement, compares it with the report |

- **reference-values (CI, per release):** publishes `snp-recipe.json` with the fixed inputs and allowed deployment inputs.
- **Reference publisher:** registers the recipe in RVPS under a profile name, and can narrow or widen the allowed values first.
- **Workload owner:** puts a boot recipe (profile plus one value per deployment input) in the pod's init-data.
- **RVPS:** at attestation, validates the boot recipe against the profile's recipe and calculates one measurement.
- **AS:** compares that measurement with the one in the authenticated report.

The SNP verifier does not calculate anything.

## 2. Artifact formats

### 2.1 Allowed value recipe: `snp-recipe.json`

This is the recipe from the proposal without the `profile` field. The profile is given to the RVPS API instead (§3).

```json
{
  "fixed_inputs": {
    "ovmf_launch_digest": "<precomputed OVMF-stage digest>",
    "ovmf_metadata": "<metadata needed to continue measurement>",
    "kernel_hash": "<approved kernel hash>",
    "initrd_hash": "<approved initrd hash>",
    "cmdline_hash": "<approved command-line hash>",
    "vmm_type": "QEMU",
    "guest_features": "<fixed feature bitmask>"
  },
  "deployment_inputs": {
    "vcpu_count": { "allowed": [2, 4, 8] },
    "guest_cpu_model": { "allowed": ["EPYC-Milan-v2", "EPYC-Genoa"] }
  }
}
```

| Field | Source |
|---|---|
| `ovmf_launch_digest` | Pre-folded digest of the OVMF firmware pages (not the file's SHA-256) |
| `ovmf_metadata` | OVMF metadata sections, the SEV hashes table location and the reset address, extracted from the OVMF binary |
| `kernel_hash`, `initrd_hash`, `cmdline_hash` | SHA-256 values that go into the SEV hashes table |
| `vmm_type`, `guest_features` | Kata/QEMU launch configuration for the release |
| `deployment_inputs` | Allowed sets. reference-values CI fills in the Kata defaults, and the publisher may change them before registering |

### 2.2 Boot recipe: in init-data

The workload owner picks one allowed value for each deployment input and names the profile. Init-data `data` values are strings, so the boot recipe is a single key:

```toml
version = "0.1.0"
algorithm = "sha384"

[data]
"aa.toml" = '''
[token_configs.kbs]
url = "http://kbs.example:8080"
'''

"snp-boot-recipe.toml" = '''
measurement_profile = "coco-0.22.0"
vcpu_count = 4
guest_cpu_model = "EPYC-Genoa"
'''
```

## 3. RVPS API

```
register(profile, snp-recipe.json)        -> stores the recipe under `profile`
calculate(profile, boot_inputs) -> digest -> validates boot_inputs against the stored recipe, returns one measurement
```

Registration uses `rvps-tool` with a new extractor type, `snp-recipe`:

```
rvps-tool register --profile coco-0.22.0 --path snp-recipe.json
```

```json
{
  "version": "0.1.0",
  "type": "snp-recipe",
  "profile": "coco-0.22.0",
  "payload": "<base64 of snp-recipe.json>"
}
```

`calculate` is a new gRPC call. The AS policy calls it through a new Rego extension:

```rego
executables := 3 if {
    input.snp
    boot := input.init_data_claims["snp-boot-recipe.toml"]
    expected := calculate_reference_value(boot.measurement_profile, boot)
    input.snp.measurement == expected
}
```

## 4. Flows

### Step 1: reference-values publishes the recipe (per release)

```mermaid
sequenceDiagram
    participant CI as reference-values CI
    participant Kata as Kata OCI artifacts
    participant Plugin as snp-recipe.sh plugin
    participant Out as Release output

    CI->>Kata: oras pull ovmf-snp, kernel, initrd (pinned digests)
    CI->>Plugin: run measurement
    Plugin->>Plugin: OVMF launch digest and metadata
    Plugin->>Plugin: kernel, initrd, cmdline hashes
    Plugin->>Plugin: fixed vmm_type and guest_features, default allowed sets
    Plugin-->>Out: snp-recipe.json (release asset, attested)
```

### Step 2: the publisher registers the recipe

```mermaid
sequenceDiagram
    participant Pub as Reference publisher
    participant RVPS
    participant Store as RVPS store

    Pub->>Pub: optionally edit allowed sets in snp-recipe.json
    Pub->>RVPS: register(profile="coco-0.22.0", snp-recipe.json)
    RVPS->>RVPS: snp-recipe extractor validates the format
    RVPS->>Store: store recipe under "coco-0.22.0"
```

Publishing a recipe does not calculate any digest.

### Step 3: launch

```mermaid
sequenceDiagram
    participant Owner as Workload owner
    participant Kata as Kata runtime + QEMU
    participant PSP as SNP firmware

    Owner->>Kata: pod with init-data (contains snp-boot-recipe.toml)
    Kata->>Kata: host-data = hash(init-data), init-data on a block device
    Kata->>PSP: launch with OVMF, kernel, initrd, cmdline, N vCPUs, CPU model
    PSP->>PSP: LAUNCH_MEASUREMENT, HOST_DATA fixed in the report
```

The boot recipe is not part of the launch measurement. It is bound to the report through `HOST_DATA`.

### Step 4: attestation

```mermaid
sequenceDiagram
    participant AA as Guest attestation agent
    participant KBS
    participant AS as Attestation Service
    participant Ver as SNP verifier
    participant Pol as AS policy
    participant RVPS

    AA->>KBS: evidence + init-data
    KBS->>AS: evidence + init-data
    AS->>Ver: verify evidence, expected init-data hash
    Ver-->>AS: claims (measurement, ...) after report signature and HOST_DATA checks
    AS->>Pol: claims + init-data (incl. boot recipe)
    Pol->>RVPS: calculate(measurement_profile, boot recipe)
    alt unknown profile or value not allowed
        RVPS-->>Pol: error
        Pol-->>AS: fail
    else valid
        RVPS->>RVPS: recipe fixed inputs + boot values -> launch digest
        RVPS-->>Pol: expected measurement
        Pol->>Pol: compare with report measurement
        Pol-->>AS: pass if equal, fail otherwise
    end
    AS-->>KBS: attestation token
```

The calculation uses the boot recipe only. RVPS never tries other allowed values to look for a match.

| Situation | Result |
|---|---|
| No boot recipe in init-data | Fail |
| Unknown profile, or a value outside the allowed set | Fail |
| Calculated measurement differs from the report | Fail |
| Calculated measurement equals the report | Pass |

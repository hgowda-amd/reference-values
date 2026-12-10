# SNP Launch Measurement Calculated at Registration Time (Option 2)

Design for computing SEV-SNP launch measurement reference values: the `reference-values` repo publishes JSON inputs per release, and RVPS calculates the launch measurement from them with the Rust [`sev`](https://github.com/virtee/sev) crate. This is the detailed companion to Option 2 (calculate at registration time) in the launch measurement issue, which covers the problem statement.

## 1. Overview

A single Kata release maps to many valid launch measurements, so the final digest has to be calculated per deployment. The work is split three ways:

- **[reference-values](https://github.com/confidential-containers/reference-values) (CI, per release):** publishes everything that does not depend on the deployment: kernel and initrd hashes, OVMF hash and metadata, and the kernel params.
- **User:** the workload or policy owner who registers the reference values. Optionally, they fill in the few deployment-specific values (vCPU count, CPU model and any extra kernel params such as the KBS address), see section 2.2.
- **RVPS:** calls the `sev` crate's launch digest calculation (`snp_calc_launch_digest`) with those inputs and stores the result as the `snp_launch_measurement` reference value. RVPS is written in Rust, so it uses the crate directly instead of depending on the Python `sev-snp-measure` tool.

| Component | Change |
| --- | --- |
| reference-values repo | New SNP measurement plugin that publishes two JSON files |
| RVPS | New `snp-measurement` extractor that calculates the launch measurement with the `sev` crate |
| Attestation Service, Kata, guest launch | None |

## 2. Flows

### 2.1 Step 1: reference-values builds the inputs (per release)

CI produces two files per release:

- [hashes.json](hashes.json): kernel and initrd hashes plus the OVMF hash and metadata.
- [runtime-config.json](runtime-config.json): kernel params assembled by the Rust runtime.

```mermaid
sequenceDiagram
    participant CI as reference-values CI
    participant OCI as Kata OCI artifacts
    participant S as SNP measurement script
    participant R as Release results

    CI->>OCI: pull ovmf-snp, kernel, initrd (pinned digests)
    CI->>S: run SNP measurement
    S->>S: hash kernel and initrd
    S->>S: extract OVMF hash and metadata
    S->>S: assemble Rust-runtime kernel params<br/>(Kata hardcoded + user-generated with Kata defaults)
    S-->>CI: hashes.json, runtime-config.json
    CI->>R: publish the two JSON files
```

### 2.2 Step 2: user registers the files, optionally with their own values

Editing the values is an optional step. It is only needed if the user:

- wants to support a non-default Kata configuration, or
- passes the Trustee values (such as the KBS address) through kernel parameters instead of the preferred initdata method.

In that case the user edits the `user_generated` fields in [runtime-config.json](runtime-config.json). Otherwise the published files are used as they are. Either way, the user registers `runtime-config.json` with `hashes.json`. RVPS calculates the digest and stores it.

```mermaid
sequenceDiagram
    participant CI as reference-values CI
    participant U as User
    participant R as RVPS (trustee)
    participant T as sev crate
    participant S as RVPS store

    CI->>U: hashes.json, runtime-config.json (per Kata release)
    opt non-default Kata config, or Trustee values passed via kernel params
        U->>U: edit user_generated fields in runtime-config.json<br/>(vcpu count, cpu_model, kernel_appends)
    end
    U->>R: calculate(hashes.json, runtime-config.json)
    R->>T: launch measurement inputs
    T-->>R: final_digest
    R->>S: insert ReferenceValue{name: "snp_launch_measurement", value: [final_digest, ...]}
```

API:

```
calculate(hashes, runtime_config) -> final_digest
```

Registration goes through `rvps-tool` with a new extractor type, `snp-measurement`:

```
rvps-tool register --path provenance.json
```

```json
{
  "version": "0.1.0",
  "type": "snp-measurement",
  "payload": "<base64 of hashes.json and runtime-config.json>"
}
```

### 2.3 Attestation

Nothing changes. When the Attestation Service asks RVPS for the SNP launch measurement reference value, RVPS returns the list of measurements calculated earlier.

## 3. Publishing multiple files from reference-values

The reference-values build today produces a single value per measurement. SNP needs two files from one measurement. Proposed change:

- A measurement entry can list the files it produces.
- The measurement writes those files to a location provided by the build.
- The build adds the files to the release results.

The SNP measurement does not add an entry to the single-value results, since it produces files rather than one value.

## 4. Artifact formats

### 4.1 hashes.json

```json
{
  "kata_version": "3.30.0",
  "kernel_hash": "<sha256 hex>",
  "initrd_hash": "<sha256 hex>",
  "ovmf": {
    "ovmf_hash": "6148c304f7d10a938fe220a0285310770e0caaaf2ac38c30d125acd981e235f1d405b3328a09e9417179642d6c8ac712",
    "metadata_items": [
      { "gpa": 8388608, "size": 36864, "section_type": "SnpSecMemory" },
      { "gpa": 8429568, "size": 12288, "section_type": "SnpSecMemory" },
      { "gpa": 8441856, "size": 4096,  "section_type": "SnpSecrets" },
      { "gpa": 8445952, "size": 4096,  "section_type": "Cpuid" },
      { "gpa": 8450048, "size": 4096,  "section_type": "SvsmCaa" },
      { "gpa": 8458240, "size": 61440, "section_type": "SnpSecMemory" },
      { "gpa": 8454144, "size": 4096,  "section_type": "SnpKernelHashes" }
    ],
    "sev_es_reset_eip": 8433668,
    "sev_hashes_table_gpa": 8457216
  }
}
```

| Field | Use |
| --- | --- |
| `kernel_hash`, `initrd_hash` | SHA-256 of the artifacts, used for the kernel/initrd/cmdline hashes table. |
| `ovmf.ovmf_hash` | 48-byte pre-folded digest of the OVMF firmware pages (not the SHA-256 of the file), as a hex string like the other hashes. |
| `ovmf.metadata_items` | OVMF metadata sections, each placed at its `gpa` by `section_type`. |
| `ovmf.sev_hashes_table_gpa` | Where the hashes table goes, inside the `SnpKernelHashes` page. |
| `ovmf.sev_es_reset_eip` | Reset address used for the AP VMSA pages. |

The OVMF hash alone is not enough, because the OVMF metadata pages are part of the measurement and cannot be recovered from the hash. With the pre-folded digest and these metadata values, the calculation can continue from where the OVMF pages left off, so RVPS does not need the OVMF binary. Keeping `ovmf_hash` as a hex string also lets a user copy it straight into `sev-snp-measure --snp-ovmf-hash` if they want to check a value by hand (`sev-snp-measure` still needs the OVMF file passed with `--ovmf` for the metadata).

### 4.2 runtime-config.json

```json
{
  "runtime": "rust",
  "kata_version": "3.30.0",
  "kata_hardcoded_kernel_params": ["..."],
  "user_generated": {
    "vcpu": 1,
    "cpu_model": "EPYC-Milan",
    "cpu_family": 25,
    "cpu_model_number": 1,
    "cpu_stepping": 1,
    "kernel_appends": [
      "agent.aa_kbc_params=cc_kbc::http://0.0.0.0:8080"
    ]
  }
}
```

- `kata_hardcoded_kernel_params`: fixed by Kata version and runtime. The user does not change them.
- `user_generated`: the only fields the user edits.
- `kernel_appends`: any extra kernel params the user passes through the Kata config (`kernel_params`), for example the KBS address when it isn't passed through initdata. Kata puts them after the rootfs params and before `selinux=`, so the calculation inserts them at the same place. The name is open for suggestions.
- `cpu_family`, `cpu_model_number`, `cpu_stepping`: optional, in addition to `cpu_model`.

### 4.3 Where each input comes from

| Source | Examples | Handled by |
| --- | --- | --- |
| Kata config toml | vcpus, vcpu type, kernel, OVMF, `dm-mod.create`, `rootfstype`, debug, `selinux`, `agent.*`, cgroup | Pre-filled with Kata defaults; the user changes only what differs in their deployment |
| Kata hardcoded | static kernel params | `kata_hardcoded_kernel_params` |
| User generated | vCPU count, CPU model, extra kernel params such as `initcall_debug` or `agent.aa_kbc_params` (KBS address) | `user_generated` (extra kernel params go in `kernel_appends`) |
| OVMF | OVMF hash, metadata, reset address | `hashes.json` (generated, not edited) |

## 5. Caveat

The launch measurement depends on the exact kernel params and their order. The reference value must be updated every time the order of the kernel params changes, for example when a new Kata release reorders them.

## 1. Core Paradigm: Workbooks & Forensic Provenance
Traditional offensive distributions prioritize package volume over operational integrity. Akilix shifts the core abstraction from static binary installation to the **Workbook Lifecycle** and **Verifiable Lineage Graph**:

Finding ➔ Observation ➔ Artifact ➔ Invocation ➔ Evidence


* **Immutable Provenance:** Every executed command is cryptographically hashed, linked to an immutable OCI container image digest (`sha256:...`), and appended to `journal.jsonl`.
* **Honest Acquisition:** Software-level safeguards (`blockdev --setro`, WWN/Serial hardware binding) are explicitly distinguished from hardware forensic write blockers.
* **Epistemic LLM Boundaries:** Machine learning outputs are strictly classified under `FACT`, `INFERENCE`, or `HYPOTHESIS`. Synthetic output can never silently become ground evidence.

---

## 2. Platform Baseline & Strategic Sovereignty
* **Host Foundation:** openSUSE Leap 16.x / Agama installer / RPM / libzypp / Btrfs / Snapper / SELinux.
* **Interface:** Sway Wayland session (keyboard-first, low latency, modern display isolation).
* **European Technology Sovereignty:** Built independently within the European openSUSE ecosystem. Fully functional offline, with zero mandatory external control planes, SaaS backends, telemetry, or US-cloud lock-in.

---

## 3. Immediate Architectural RFCs (Call for Contributors)

### RFC-01: Rootless Container Capabilities vs. Security Tooling
* **Challenge:** Tools like Nmap (SYN scans), Scapy, and GDB/Volatility require `CAP_NET_RAW`, `CAP_NET_ADMIN`, or `CAP_SYS_PTRACE`, which rootless Podman user namespaces restrict by default.
* **Goal:** Implement granular, profile-based Linux capability delegation without ever granting `--privileged`.

### RFC-02: Preserving Evidence Filesystem Metadata under SELinux
* **Challenge:** Standard Podman `:Z` or `:z` volume flags rewrite SELinux inode extended attributes (`container_file_t`) on target paths, altering timestamps and forensic metadata on raw images or evidence mounts.
* **Goal:** Design custom SELinux policies (`udica` / targeted type enforcement) that allow containers read-only access to host evidence mount points without mutating inode xattrs.

### RFC-03: Snapper Subvolume Isolation for Workbooks
* **Challenge:** System updates and rollbacks via Snapper must never revert, branch, or orphan an active forensic engagement or uncommitted journal stream.
* **Goal:** Isolate all workbook storage (`/var/lib/akilix/workbooks`) onto a dedicated top-level Btrfs subvolume (`@workbooks`) excluded from Snapper configurations, with optional `nodatacow` (`chattr +C`) allocation for large disk images.

### RFC-04: Out-of-Band Process Telemetry via eBPF
* **Challenge:** Invocations capturing only standard `stdout`/`stderr` miss ephemeral files written to container `/tmp` or out-of-band network sockets.
* **Goal:** Evaluate attaching lightweight eBPF cgroup probes to log file descriptor and network activity directly into the workbook's `journal.jsonl`.

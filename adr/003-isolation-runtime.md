# ADR-003: Isolation runtime

Status: Proposed · Date: `<date>`

## Context

Agent pods run model-chosen commands on untrusted input. A shared host kernel (plain `runc`) is too weak a boundary (06 T6). The runtime is selected per pod through `RuntimeClass`.

## Options

### A: runc + hardening only (seccomp, AppArmor/SELinux, restricted PSS)
- **Pros:** no compatibility issues; no overhead.
- **Cons:** shares the host kernel, so a kernel bug means escaping to the node.

### B: gVisor (`runsc`)
- **Pros:**
  - A user-space kernel that intercepts syscalls; strong isolation without hardware virtualization.
  - Works on ordinary cloud VMs.
  - Some managed offerings support it natively.
- **Cons:**
  - Not every syscall is supported; some workloads behave differently.
  - I/O-heavy builds have overhead.
  - Building container images inside needs a rootless builder.

### C: Kata Containers / microVMs
- **Pros:** each pod gets its own guest kernel inside a lightweight VM, the strongest boundary of the three. Good compatibility.
- **Cons:**
  - Needs hardware virtualization: bare-metal nodes or nested virtualization.
  - Higher per-pod overhead.
  - More moving parts.

## Criteria

| Criterion | Weight | A | B | C |
|---|---|---|---|---|
| Isolation strength | must | low | high | highest |
| Available on our node types | must | ✓ | | |
| Path workloads (build/test) run correctly | must | ✓ | test | ✓ |
| Overhead | medium | none | low–med | med |
| Operational complexity | medium | low | med | high |

## Default recommendation

**B (gVisor)** as the default, if the path workloads pass a compatibility spike. Use **C** for paths that need full syscall compatibility, where bare metal or nested virtualization is available. Never A alone for agent pods.

## Spike checklist

- [ ] Each path's build and test commands run under the runtime; record their duration against runc.
- [ ] A rootless image build works, or image builds go to CI instead.
- [ ] Egress policy and DNS behave as expected under the runtime.
- [ ] Runtime detection (eBPF) still sees what it needs to. Some sensors see less inside gVisor; check yours.

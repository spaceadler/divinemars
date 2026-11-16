# Divine Mars

> **"A Temple on Mars."** A Ring-0 Nock interpreter for ZealOS (a TempleOS fork), running Urbit's VM on bare-metal x86-64.

![Language](https://img.shields.io/badge/Language-HolyC-gold)
![Ring](https://img.shields.io/badge/Ring-0-red)
![Status](https://img.shields.io/badge/Status-Sandbox-lightgrey)

## Overview

Modern computing is a stack of lies: VMs in containers in runtimes on kernels we didn't compile. Divine Mars strips that away. ZealOS (identity-mapped, JIT-compiled, Ring 0) hosts Urbit (a strict, functional, immutable state machine), with no `libc`, no `libuv` and no memory protection. It's a playground for learning HolyC; the research in [`Research.md`](Research.md) is the work so far.

## Architecture

```mermaid
flowchart TB
    hw["x86-64 hardware"] <-->|"interrupts, memory hooks"| nock
    subgraph zeal["ZealOS · Ring 0 · one system task"]
        nock["HolyC Nock interpreter<br/>(the bridge)"]
        loom[("The Loom<br/>2 GB arena")]
        nock <--> loom
    end
    nock <--> urbit["Urbit<br/>(the universe)"]
```

## Memory Model

```
 0x0          2 GB                  4 GB    0x4_0000_0000          + 2 GB
 ├─────────────┤                     │      ├──────────────────────────┤
 │ code heap   │                     │      │ the Loom (Urbit memory)  │
 │ (ZealOS JIT)│                     │      │ 32-bit offsets from base │
 └─────────────┘                     │      └──────────────────────────┘
                                             bump allocator, "road" model
```

## Open Problems

| Component | Status | Challenge |
|---|---|---|
| Nock interpreter | 🚧 | A non-recursive stack, so Ring 0 can't overflow |
| Loom allocator | 🚧 | Urbit's "road" model on a bare-metal bump allocator |
| Networking | 🛑 | Raw UDP straight off the `E1000` interrupt |
| Noun packing | ⚠️ | 32-bit atoms in 64-bit HolyC registers |

## Planned Workflow

```c
#include "::/Home/divinemars/Load.CC"   // the manifest
Comp("Nock.CC");                         // compile the Nock kernel
U99Boot("zod");                          // boot a fake zod
```

Needs ZealOS on real hardware or QEMU/VirtualBox, with 4 GB of RAM or more. In Ring 0 a bad pointer doesn't segfault; it reboots the machine.

**"The Temple is built one stone at a time."**

---
*powered by logic, coffee, and many sleepless nights*

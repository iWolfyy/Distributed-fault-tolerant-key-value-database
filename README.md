# RustKV — Distributed Fault-Tolerant Key-Value Database

RustKV is a key-value database written in Rust. It is designed to run as a **cluster of nodes** that
keep working when some of those nodes fail.

> **Status:** early stage. The Cargo workspace and crate layout are in place. The crates currently
> hold placeholder code only.

## What it is (in simple terms)

A key-value database stores data as pairs, like a dictionary:

```
SET user:42  "Alice"
GET user:42  -> "Alice"
DELETE user:42
```

**Distributed** means the data is kept on several machines (nodes) instead of one.
**Fault-tolerant** means that if a node crashes or loses its network connection, the cluster keeps
serving reads and writes and no acknowledged data is lost.

## Project structure

```
.
├── Cargo.toml              # Workspace definition (edition 2024, shared version/license)
├── Cargo.lock
├── rustfmt.toml            # Formatting rules (max width 100)
└── crates/
    ├── rustkv-core/        # Shared types and core logic
    ├── rustkv-storage/     # How data is stored on a single node
    ├── rustkv-network/     # How nodes and clients talk to each other
    └── rustkv-server/      # The runnable binary that ties everything together
```

| Crate | Kind | Responsibility |
|-------|------|----------------|
| `rustkv-core` | library | Common building blocks used by every other crate: keys, values, commands (`GET`/`SET`/`DELETE`), errors, configuration, and the cluster coordination logic. |
| `rustkv-storage` | library | The local storage engine on each node: an in-memory store plus durable on-disk persistence (for example a write-ahead log and snapshots) so a node can recover after a restart. |
| `rustkv-network` | library | Communication: the client-facing API and node-to-node messages (replication, heartbeats, leader election). |
| `rustkv-server` | binary | The executable you run on each machine. It reads configuration, starts storage and networking, and joins the cluster. |

Splitting the project this way keeps each concern isolated and testable: storage can be tested
without a network, and the network layer can be tested without real disks.

## Scope

**In scope (planned):**

- Basic key-value operations: `GET`, `SET`, `DELETE`.
- Durable storage on each node, with recovery after a crash or restart.
- Replication of every write to multiple nodes.
- A consensus protocol (such as Raft) so nodes agree on the order of writes and elect a new leader
  automatically when the current one fails.
- Cluster membership: nodes detect each other and notice when a node goes down.
- A client interface for sending commands to the cluster.

**Out of scope (for now):** SQL or complex queries, secondary indexes, multi-key transactions,
and authentication.

## Goal

The end goal is a small but correct distributed database where you can:

1. Start a cluster of, for example, 3 or 5 nodes.
2. Read and write keys through any node.
3. Kill a minority of the nodes (1 of 3, or 2 of 5) and see the cluster keep working, with a new
   leader elected and no committed data lost.
4. Restart the failed nodes and watch them catch up automatically.

## Getting started

### Prerequisites

- [Rust](https://rustup.rs/) 1.85 or newer (the workspace uses edition 2024).
- **Windows:** Visual Studio C++ Build Tools (the "Desktop development with C++" workload), which the
  MSVC Rust toolchain needs for linking. Run cargo from PowerShell or `cmd`, not Git Bash, because
  Git Bash ships its own `link.exe` that can shadow the MSVC linker.

### Build, test, run

```sh
cargo build --workspace
cargo test --workspace
cargo run -p rustkv-server
```

### Formatting

```sh
cargo fmt --all
```

## License

MIT

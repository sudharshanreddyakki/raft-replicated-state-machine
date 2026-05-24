# Raft-Based Replicated State Machine

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**A strongly consistent configuration service built on the Raft consensus algorithm featuring leader election, log replication, quorum writes, and failure recovery during network partitions.**

</div>

---

## The Problem

Distributed systems need a single source of truth for configuration data. Without consensus, split-brain scenarios produce conflicting state across nodes, leader failures without election protocols cause service downtime, and log divergence during partitions leads to data inconsistency.

---

## What This Proves

- Leader re-election time under forced node crashes
- System behavior when quorum cannot be established
- Log consistency after delayed follower recovery

---

## Architecture

RAFT CLUSTER (3-5 nodes):
- Leader Node: Receives all writes, replicates to followers
- Follower Nodes: Replicate log entries, redirect reads/writes to leader
- Candidate State: Triggered on election timeout, requests votes

CONSENSUS FLOW:
1. Client sends write request to any node
2. Node redirects to current leader
3. Leader appends entry to its log
4. Leader replicates to majority of followers (quorum)
5. Once majority ACK, leader commits and responds to client
6. Followers commit on next heartbeat

FAILURE SCENARIOS HANDLED:
- Leader crash: Followers detect timeout, start election, new leader elected
- Network partition: Minority partition cannot make progress (no quorum)
- Follower lag: Log replication catches up on reconnect

---

## Key Engineering Decisions

### Why Raft over Paxos?
Raft was designed for understandability. The leader-centric model makes log replication straightforward and election logic deterministic. For a configuration service where correctness over availability is the priority, Raft's strong consistency guarantees match the use case.

### Optimistic Concurrency Control
Each log entry carries a term number and index. Followers reject entries that conflict with their local log, ensuring the leader always has the most up-to-date state before committing.

---

## Validation

- Forced node crashes during active write operations
- Network partition simulation isolating leader from majority
- Delayed follower reconnect with diverged log state
- Verified log consistency across all nodes post-recovery

---

## Performance Characteristics

| Scenario | Behavior |
|----------|----------|
| Leader crash recovery | New leader elected within 2-3 election timeouts |
| Quorum unavailable | Writes blocked (safety over availability) |
| Follower catch-up | Log replication from last match index |
| Split-brain prevention | Minority partition rejects all writes |

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Implementation | Python |
| Persistent Storage | PostgreSQL |
| Containerization | Docker |
| Transport | gRPC / TCP sockets |

---

## Author

**Sudharshan Reddy Akki** - Full-Stack Software Engineer
MS Computer Science, University of Illinois Springfield

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sudharshanreddyakki)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/sudharshanreddyakki)

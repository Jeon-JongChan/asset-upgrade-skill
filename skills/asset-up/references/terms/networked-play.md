# Networked play

| Term | Usage |
|---|---|
| **Authoritative Server** | Let the server decide shared outcomes. |
| **Tick Rate** | Set simulation updates per second independently of rendering. |
| **Latency / Round-Trip Time (RTT)** | Distinguish one-way delay from request and response time. |
| **Jitter / Packet Loss** | Separate arrival-time variation from missing data. |
| **Replication / Snapshot** | Distribute state changes or samples at specific times. |
| **Client-Side Prediction** | Display local input effects before confirmation arrives. |
| **Server Reconciliation** | Reapply pending inputs after receiving authoritative state. |
| **Entity Interpolation** | Smooth remote motion between buffered states. |
| **Lag Compensation** | Account for what a player could see when acting. |
| **Rollback Netcode** | Restore an earlier state and replay corrected input. |

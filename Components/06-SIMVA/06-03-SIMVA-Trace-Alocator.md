## 06.03. SIMVA Trace Alocator
SIMVA Trace Alocator relocates traces to make them accessible to users.

![Screenshot](img/06-Traces-Alocator.png?raw=true "SIMVA Trace alocator")

This figure shows how Simva handles storage. Incoming traces from game interactions are queued into Kafka and stored by Minio for later retrieve and they are moved into a per-user folder structure to enable per-user access.
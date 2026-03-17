# Centralized Logging Architecture

This infrastructure includes a centralized logging system based on **Loki** and **Fluent Bit**, designed to collect logs from multiple components in a consistent and controlled way.

## Logging Collector (Loki)

* A **log collector** based on the official **Loki image** is part of the infrastructure.
* The collector **starts automatically when the infrastructure is brought up**.
* Loki acts as the central endpoint for all log ingestion and storage.

## Fluent Bit on Infrastructure Machines

* **Fluent Bit is preinstalled on all infrastructure machines**.
* Each instance is configured with a **custom Fluent Bit configuration**, specifically tailored to:

  * Collect only the relevant logs
  * Apply the required parsing, filtering, and labeling
  * Forward logs to the central Loki collector
* Log forwarding from these machines is therefore **automatic and transparent**.

## Attacker Containers Logging

* In **attacker containers**, log forwarding to Loki is **not automatic**.
* Logs are sent **manually**, depending on the specific testing or attack scenario.
* This design choice allows:

  * Greater flexibility during offensive/security testing
  * Explicit control over when and what logs are sent to the collector

## Loki Endpoints

### Host Machine (Testing)

* When testing directly from the **host machine**, Loki is reachable at:

```
127.0.0.1:3100
```

### Containers Network

* All containers must reference Loki using the **internal infrastructure address**:

```
10.1.0.254:3100
```

* This address is the **only valid Loki endpoint** for containerized components.

### log format

```Bash
smoloki -b http://10.1.0.254:3100 '{"job":"<SMOLOKI_JOB>","level":"<SMOLOKI_LEVEL>","host":"<HOSTNAME>" }' '{"message":"<$SMOLOKI_MESSAGE>"}'
```

# MongoDB Query Tuning & Recovery

**Design published · implementation and measurements pending**

A self-managed MongoDB lab built around one retail workload and two operational incidents: the primary goes offline, and a valid write is followed by an accidental delete. The lab will show how the replica set resumes accepting writes, how an isolated restore recovers the state before the delete, and how a compound index changes the cost of the same customer invoice query.

| What the lab tests | What a reviewer will see |
| --- | --- |
| Three-node replica set and unplanned primary loss | Election timeline, client-visible write interruption, and reconciliation of majority-acknowledged writes |
| Full restore and oplog-bounded point-in-time recovery | Baseline, cutoff, and full-replay comparisons with exact BSON timestamps and data checks |
| Compound-index tuning | Before/after explain plans, scan counts, identical result sets, and repeated latency measurements |
| Least-privilege access | Positive and negative permission tests for each operational account |
| Repeatable operations | Ansible rerun summary, Python health report, and a Bash backup manifest |

## Architecture

```mermaid
flowchart LR
    A[Ansible controller] --> N1[mongo1]
    A --> N2[mongo2]
    A --> N3[mongo3]
    W[PyMongo workload and health probe] --> RS[Replica-set seed list]
    RS --> N1
    RS --> N2
    RS --> N3
    N1 --- N2
    N2 --- N3
    N3 --- N1
    RS --> B[Backup and oplog capture]
    B --> S[(Private backup storage)]
    S --> R[Isolated restore target]
    R --> V[Data and index validation]
```

Ansible will configure three private Linux VMs. Each MongoDB Community member has a vote, its own persistent disk and a stable DNS name. The primary role can move between nodes. Clients use all three seed addresses and the replica-set name. The restore target lives outside the source replica set and remains isolated from application traffic. A single laptop can host the VMs for the demo, which tests loss of a member but shares a physical failure domain.

The dataset is [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii), a real retail transaction workbook by Daqing Chen, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Import one document per source row using a stable sheet-and-row ID. Preserve cancellations, signed quantities and decimal prices. Retain rows without customer IDs and exclude them from the selected customer lookup. Pin the dataset checksum, row count, imported date range, MongoDB and Database Tools versions, and VM specs with every run. Keep source files, credentials and backups outside Git.

## 1. Deploy the replica set and verify failover

The playbook will install pinned packages, render the service configuration, configure private network access, deploy TLS and member authentication, and start MongoDB. Bootstrap replica-set membership and the first admin through an explicitly gated local task, then create application and operational accounts. Use Ansible Vault and suppress sensitive task output. Gate rolling restarts on quorum and member health. Run the playbook twice and record whether the second run leaves the intended state unchanged.

A PyMongo probe will submit uniquely identified writes with majority write concern and a bounded timeout. During steady traffic, stop the current primary on a disposable lab member. Record the last successful write, fault injection, first observed new primary, first successful majority write after the fault, and rejoin of the stopped member. Record retry outcomes separately so client retry behavior is visible. Reconcile all acknowledged write IDs after the election and check that duplicate IDs were not created. A successful election alone does not prove the workload recovered.

## 2. Restore a full backup and recover to an oplog cutoff

**Full restore.** A Bash wrapper will run a full replica-set-member `mongodump --oplog`, check exit status, and record versions, time bounds, artifact size and checksum. Restore into a fresh isolated instance with `mongorestore --oplogReplay`. Compare counts, index definitions, signed totals, and a digest over sorted benchmark results. The dump's bundled oplog only covers writes during the dump.

**Point-in-time drill.** Start with a separate full baseline while fixture writes are paused so all collection data represents the pre-incident state. Record the baseline oplog position on a caught-up source member. Resume a controlled, single-document workload. Write a known marker, then delete a known fixture document and record the delete's exact BSON oplog timestamp `seconds:ordinal`. Capture the ordered post-baseline oplog interval while it is still retained. Confirm the chosen source is caught up and the interval includes both operations. Abort on rollover, a source election during capture, or an unverifiable boundary.

Prepare a staging copy of the full baseline with the captured BSON segment as its sole replay input. Rehearse on pinned tools with a dedicated replay identity and a disposable target. Use `mongorestore --oplogReplay --oplogLimit=<deleteTimestamp>`; the cutoff is exclusive. The restored target must contain the earlier marker and the original document. As a control, replay the same segment without the cutoff into a second fresh target and verify that the document is gone. Perform no namespace filtering on the replay. Keep the drill scoped to a quiet lab, single-document changes and a verified oplog interval. A production continuous-backup design would need durable log capture, continuity checks across failovers, retention and repeated restore validation.

Report observed restore time from the start of recovery to successful validation. Report the time gap between the incident and the last verified recovered write separately. Report these values as observations from the lab drill.

## 3. Compare explain plans before and after indexing

Use a customer ID and a fixed invoice-date range selected before tuning. Run the same filter, descending date sort and projection before and after adding `{customer_id: 1, invoice_date: -1}`. Save `explain("executionStats")` with the winning plan, presence of a blocking sort, `nReturned`, `totalDocsExamined` and `totalKeysExamined`. Verify document IDs and output values match. Compare relative order only for distinct timestamps unless the benchmark specifies a tie-breaker.

Measure client-side p50 and p95 separately across repeated warm runs on the same data and VM resources. Report sample count, index size, and any change in write throughput observed under the same workload. The experiment can pass even if results show little benefit; the evidence is the two plans and a reproducible comparison.

## 4. Apply and test access boundaries

| Identity | Intended access | Negative test |
| --- | --- | --- |
| Application reader | Read retail data | Insert into the retail collection |
| Importer | Write to the retail database | Change server-wide settings or roles |
| Health probe | Read cluster health and replication state | Modify retail data |
| Backup runner | Read what the dump requires | Modify retail data or user roles |
| Restore operator | Restore/replay on the isolated target | Authenticate to the source using restore credentials |

Use database-scoped roles for application identities and reserve bootstrap privileges for the deployment step. Scope and test any extra oplog-read permission separately. Log each expected denial as well as each successful operation. Ensure backup manifests and health output never include connection credentials.

## Planned repository layout

| Path | Planned responsibility |
| --- | --- |
| `ansible/` | Inventory, replica-set provisioning, user and role configuration, backup timer, restore-target configuration |
| `scripts/health_check.py` | Report primary, member states, replication lag and write readiness, with nonzero exit on a failed check |
| `scripts/backup.sh` and `scripts/restore.sh` | Create and verify a backup manifest, check target identity, and run the isolated restore |
| `scripts/import_retail.py` and `scripts/benchmark.py` | Load real retail rows idempotently and record the two query plans and timings |
| `runbooks/` and `evidence/` | Failover and recovery steps, redacted JSON output, and the final results summary |

Implementation order: **deploy and test roles → load data and benchmark → run failover → validate full restore and cutoff replay**. Each completed milestone will link to a runbook and captured evidence here.

## References

- [MongoDB replica-set elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
- [MongoDB `mongodump`](https://www.mongodb.com/docs/database-tools/mongodump/) and [`mongorestore`](https://www.mongodb.com/docs/database-tools/mongorestore/)
- [MongoDB explain results](https://www.mongodb.com/docs/manual/reference/explain-results/)
- [Ansible MongoDB replica-set module](https://docs.ansible.com/projects/ansible/latest/collections/community/mongodb/mongodb_replicaset_module.html)

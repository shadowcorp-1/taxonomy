# taxonomy

# The Complete Software Category List

Numbering scheme: **Section → Sub-section → Table rows**. Format is consistent throughout: `Category | What It Is`. No section summaries.

---

## 1. Infrastructure, Cloud & Compute

### 1.1 Cloud & Compute Platforms

| Category | What It Is |
|---|---|
| IaaS / VM platforms | Virtual machines, bare metal, dedicated hosts |
| Hyperscale cloud | Public cloud compute, storage, networking bundles |
| GPU clouds | On-demand GPU/accelerator clusters for training and inference |
| Sovereign clouds | Jurisdiction-bound cloud regions with local control |
| Private cloud | On-premises cloud stacks (OpenStack, VMware, Nutanix) |
| Hybrid cloud management | Unified control plane across public/private |
| Edge cloud | Compute at cell towers, retail sites, vehicles, ships |
| Bare-metal provisioning | Automated physical server deployment |
| Batch & HPC scheduling | Job schedulers for scientific and engineering workloads |
| Mainframe & midrange software | z/OS, AS/400, COBOL modernization tooling |
| Virtualization & hypervisors | Type 1/2 hypervisors, microVMs, container VMs |
| Cloud migration tooling | Discovery, dependency mapping, migration waves |
| Cloud cost optimization (FinOps) | Cost visibility, rightsizing, commitment planning |
| Reserved capacity & savings plans | Commitment management and marketplace |
| Green / carbon-aware computing | Carbon intensity scheduling, emissions reporting |
| Confidential computing | TEE-based enclaves, attestation, encrypted memory |

### 1.2 Storage & Data Systems

| Category | What It Is |
|---|---|
| Object storage | S3-compatible buckets, lifecycle, tiering |
| Block storage | Volumes, SAN, NVMe-oF, snapshots |
| File storage | NFS, SMB, parallel file systems, Lustre, GPFS |
| Distributed file systems | CephFS, HDFS, Gluster, JuiceFS |
| Archival & cold storage | Glacier-class, tape, optical |
| Backup & disaster recovery | Snapshot orchestration, replication, DR runbooks |
| Data protection & ransomware resilience | Immutable backups, air gaps, recovery validation |
| Storage management & observability | Capacity, performance, tiering analytics |
| Software-defined storage | SDS control planes and erasure coding |
| Data mobility & migration | Cross-cloud and cross-site transfer |

### 1.3 Networking & Edge

| Category | What It Is |
|---|---|
| SDN controllers | Programmable network control planes |
| SD-WAN | Branch connectivity, policy-based routing |
| Service mesh | East-west traffic, mTLS, traffic shifting |
| Load balancers & ADC | L4/L7 balancing, TLS termination |
| DNS & traffic management | Authoritative DNS, GSLB, failover |
| CDN & edge compute | Caching, edge functions, WAF at edge |
| DDoS mitigation | Volumetric and application-layer scrubbing |
| VPN & ZTNA | Remote access, device posture, micro-tunnels |
| Network observability | Flow logs, packet capture, topology mapping |
| Network simulation & digital twin | Topology modeling, failure testing |
| Private wireless | Private LTE/5G, CBRS, neutral host |
| Mesh & tactical networking | MANET, waveform control, crypto |
| Time-sensitive networking (TSN) | Deterministic Ethernet for industrial/robotics |
| Satellite & NTN networking | LEO/MEO/GEO links, direct-to-device |

### 1.4 Data Integration & Pipelines

| Category | What It Is |
|---|---|
| ETL / ELT platforms | Extract, transform, load orchestration |
| Connectors & CDC | Change data capture, hundreds of SaaS connectors |
| Reverse ETL | Pushing warehouse data into operational tools |
| Streaming platforms | Kafka-class event buses, stream processing |
| Workflow / DAG orchestration | Airflow-class schedulers, durable execution |
| Data virtualization | Query federation without movement |
| Schema registries | Contract enforcement, evolution, compatibility |
| Data contracts | Producer/consumer SLAs, validation |
| File transfer & MFT | Managed file transfer, B2B EDI |
| iPaaS | Point-to-point integration, no-code connectors |

### 1.5 Platform, API & Developer Infrastructure

| Category | What It Is |
|---|---|
| API gateways | Rate limiting, auth, monetization, routing |
| API management | Lifecycle, portal, versioning, analytics |
| RPC frameworks | gRPC, Thrift, JSON-RPC |
| Serialization & IDL | Protobuf, Avro, CBOR, FlatBuffers |
| Message brokers | Pub/sub, queues, request/reply |
| Event streaming & CDC | Event backbone, outbox patterns |
| Service discovery | Registry, health checks, sidecar discovery |
| Configuration management | Feature/config as a service |
| Secrets management | Vaults, rotation, dynamic credentials |
| Policy engines | OPA-class admission and authorization |
| Platform engineering portals | Internal developer platforms, golden paths |
| Service catalogs | Ownership, scorecards, maturity |
| Developer marketplaces | API listings, SDK distribution, sandboxes |

---

## 2. Databases & Data Management

### 2.1 Operational Databases

| Category | What It Is |
|---|---|
| Relational OLTP | Postgres, MySQL, SQL Server, Oracle, Db2 |
| Distributed SQL | CockroachDB, Spanner-class, Yugabyte |
| NewSQL / HTAP | Hybrid transactional-analytical engines |
| NoSQL document | MongoDB, Couchbase, Firestore |
| Wide-column | Cassandra, ScyllaDB, HBase, Bigtable |
| Key-value | Redis, Valkey, DynamoDB, Memcached |
| In-memory databases | IMDBs, caching tiers, grid caches |
| Embedded databases | SQLite, DuckDB, RocksDB, LevelDB |
| Time-series databases | InfluxDB, Timescale, QuestDB, VictoriaMetrics |
| Graph databases | Neo4j, Neptune, TigerGraph, JanusGraph |
| Vector databases | Pinecone, Weaviate, Milvus, Qdrant, pgvector |
| Search engines | Elastic, OpenSearch, Solr, Meilisearch, Typesense |
| Multi-model databases | ArangoDB, OrientDB, Couchbase |
| Ledger databases | Immutable audit logs, QLDB-class |
| Spatial databases | PostGIS, GeoMesa, spatial extensions |
| Mobile & edge databases | Offline-first sync, CRDTs, local-first |

### 2.2 Analytical Databases & Warehouses

| Category | What It Is |
|---|---|
| Cloud data warehouses | Snowflake, BigQuery, Redshift, Synapse |
| Lakehouse platforms | Databricks, Iceberg, Delta Lake, Hudi |
| OLAP engines | ClickHouse, Druid, Pinot, StarRocks, Doris |
| Query engines | Trino, Presto, Spark SQL, Dremio |
| Data lake storage | Parquet/ORC on object storage, table formats |
| Semantic layers | Metrics definitions, governed self-service |
| BI platforms | Dashboards, exploration, storytelling |
| Embedded analytics | In-app reporting SDKs |
| Real-time analytics | Streaming SQL, sub-second dashboards |
| Notebook & data science platforms | Collaborative notebooks, compute sessions |

### 2.3 Data Governance, Catalog & Quality

| Category | What It Is |
|---|---|
| Data catalogs | Metadata, search, lineage, ownership |
| Data lineage | Column-level provenance across systems |
| Data quality | Profiling, rules, anomaly detection, SLAs |
| Master data management | Entity resolution, golden records |
| Reference data management | Code sets, hierarchies, mappings |
| Privacy & PII discovery | Classification, tagging, masking |
| Data access governance | Row/column policies, entitlement reviews |
| Data observability | Freshness, volume, schema drift alerts |
| Data marketplace | Internal data product exchange |
| Synthetic data platforms | Generation, validation, privacy guarantees |

---

## 3. DevOps, DevTools & Software Supply Chain

### 3.1 Source, Review & Collaboration

| Category | What It Is |
|---|---|
| Git hosting & code review | Repos, pull requests, code owners |
| Monorepo tooling | Build graphs, affected-only builds, caching |
| Code search | Cross-repo semantic and regex search |
| Pair programming & IDE collaboration | Live share, cloud IDEs |
| Code quality & linting | Static analysis, formatting, style enforcement |
| Technical debt tracking | Complexity, duplication, coverage trends |
| Documentation-as-code | Docs sites, API references, runbooks |

### 3.2 Build, CI/CD & Infrastructure as Code

| Category | What It Is |
|---|---|
| CI/CD platforms | Pipelines, runners, artifacts, approvals |
| GitOps controllers | Declarative continuous delivery from Git |
| Infrastructure as code | Terraform, Pulumi, CloudFormation, Crossplane |
| Configuration management | Ansible, Chef, Puppet, Salt |
| Image & VM building | Packer, image pipelines, golden images |
| Release orchestration | Progressive delivery, canaries, blue/green |
| Feature flags | Runtime toggles, experimentation hooks |
| Deployment automation | Rollback, environment promotion |
| Environment management | Ephemeral preview environments |
| Build farms & remote execution | Distributed compilation, caching |

### 3.3 Containers, Orchestration & Runtime

| Category | What It Is |
|---|---|
| Container runtimes | containerd, CRI-O, Docker, Podman |
| Kubernetes distributions | Managed and self-hosted K8s |
| Serverless / FaaS | Functions, event-driven runtimes |
| Knative / scale-to-zero | Request-driven autoscaling runtimes |
| Service mesh | Istio, Linkerd, Envoy-based |
| WASM runtimes | Wasmtime, Wasmer, edge WASM |
| MicroVM & sandbox runtimes | Firecracker, gVisor, Kata |
| Container security | Image scanning, runtime policy, admission |
| Cluster cost & capacity | Bin packing, autoscaling, spot orchestration |

### 3.4 Software Supply Chain Security

| Category | What It Is |
|---|---|
| SBOM generation & management | CycloneDX, SPDX, dependency inventories |
| Artifact repositories | Nexus, Artifactory, registries |
| Package managers | npm, PyPI, Maven, NuGet, Cargo, Go modules |
| Dependency scanning | Vulnerable and outdated dependency detection |
| License compliance | OSS license policy, attribution |
| Code signing | Sigstore, Cosign, hardware-backed signing |
| Provenance & attestation | SLSA, in-toto, build provenance |
| Reproducible builds | Hermetic builds, bit-for-bit verification |
| Malware & typosquatting detection | Malicious package detection |
| Software composition analysis | SCA across source and binaries |

### 3.5 Testing, Verification & Quality

| Category | What It Is |
|---|---|
| Unit / integration / e2e testing | Test frameworks and runners |
| Contract testing | Consumer-driven API contracts |
| Load & performance testing | k6, JMeter, Gatling, Locust |
| Chaos engineering | Fault injection, game days |
| Fuzzing | Coverage-guided fuzzing, OSS-Fuzz |
| Formal verification | TLA+, Alloy, Coq, Lean, Dafny |
| Static analysis | SAST, dataflow analysis, taint tracking |
| Dynamic analysis | DAST, IAST, RASP |
| Test data management | Synthetic data, masking, fixtures |
| Device & browser farms | Real-device and cross-browser test grids |
| Accessibility testing | WCAG automated and manual audits |
| Localization testing | Pseudo-localization, locale coverage |

---

## 4. Observability, Reliability & Operations

### 4.1 Observability

| Category | What It Is |
|---|---|
| Metrics platforms | Time-series metrics, Prometheus-class |
| Log management | Aggregation, indexing, retention |
| Distributed tracing | Span collection, service maps |
| APM | Application performance monitoring |
| Real user monitoring | Browser and mobile telemetry |
| Synthetic monitoring | Probes, uptime, transaction checks |
| Continuous profiling | CPU/memory profiling in production |
| eBPF observability | Kernel-level tracing and networking |
| Observability pipelines | OpenTelemetry collectors, routing |
| AIOps | Anomaly detection, correlation, root cause |
| Incident analytics | MTTR, change failure rate, error budgets |

### 4.2 Incident, Reliability & Operations

| Category | What It Is |
|---|---|
| Incident management | Paging, escalation, war rooms |
| On-call scheduling | Rotations, escalation policies |
| Status pages | Public and internal communication |
| Postmortem & RCA | Templates, action tracking, blameless reviews |
| Runbook automation | Executable runbooks, auto-remediation |
| Error budgets & SLOs | Reliability targets and burn alerts |
| Change management | Deployment approvals and audit trails |
| Capacity planning | Forecasting, headroom, scenario modeling |
| Disaster recovery orchestration | Failover drills, RTO/RPO tracking |
| Business continuity | COOP planning, dependency mapping |

### 4.3 Cost, FinOps & Sustainability

| Category | What It Is |
|---|---|
| Cloud cost management | Allocation, showback, anomaly detection |
| Kubernetes cost optimization | Namespace/tenant cost attribution |
| Commitment planning | Savings plans, reserved instance coverage |
| Unit economics tooling | Cost per request, per tenant, per model |
| Green software tooling | Carbon intensity, energy attribution |

---

## 5. Security & Cybersecurity

### 5.1 Endpoint, Host & Workload Security

| Category | What It Is |
|---|---|
| EPP / NGAV | Antivirus, next-gen prevention |
| EDR / XDR | Endpoint and extended detection and response |
| MDR | Managed detection and response |
| Server workload protection | CWPP, runtime defense |
| Container & Kubernetes security | Image, admission, runtime, KSPM |
| Mobile threat defense | MDM/MAM-adjacent security |
| Device posture & trust | Attestation, health verification |
| Firmware & boot integrity | Secure boot, measured boot, TPM |
| Endpoint DLP | Data loss prevention on endpoints |
| Patch & vulnerability management | Scanning, prioritization, remediation |

### 5.2 Network & Perimeter Security

| Category | What It Is |
|---|---|
| NGFW / firewall management | Policy orchestration, rule analysis |
| IDS / IPS / NDR | Network detection and response |
| DDoS protection | Volumetric and L7 mitigation |
| Secure web gateway | URL filtering, TLS inspection |
| Email security | Phishing, BEC, attachment sandboxing |
| DNS security | Protective DNS, tunneling detection |
| SASE / SSE | Converged network and security edge |
| ZTNA | Zero-trust network access |
| Microsegmentation | East-west policy enforcement |
| NAC | Network access control, device onboarding |
| OT network security | Protocol-aware ICS monitoring |
| Wireless security | Rogue AP detection, WIPS |

### 5.3 Cloud & Application Security

| Category | What It Is |
|---|---|
| CSPM | Cloud security posture management |
| CIEM | Cloud identity entitlement management |
| CNAPP | Converged cloud-native app protection |
| CASB | Cloud access security broker |
| SSPM | SaaS security posture management |
| WAF | Web application firewall |
| API security | Discovery, schema analysis, abuse detection |
| Bot management | Automated traffic mitigation |
| DAST / SAST / SCA | AppSec testing stack |
| ASPM | Application security posture management |
| Software supply chain security | SBOM, signing, provenance |
| Secrets scanning | Hardcoded credential detection |
| IaC scanning | Misconfiguration in Terraform/K8s |
| Penetration testing platforms | Continuous pentest, bug bounty ops |

### 5.4 Identity, Access & Privilege

| Category | What It Is |
|---|---|
| IAM / IDaaS | SSO, federation, directory sync |
| MFA & passwordless | FIDO2, passkeys, TOTP |
| IGA | Identity governance and administration |
| PAM | Privileged access management |
| ITDR | Identity threat detection and response |
| CIEM | Cloud entitlement rightsizing |
| Machine identity | Workload identity, SPIFFE, cert lifecycle |
| Customer identity (CIAM) | Registration, consent, progressive profiling |
| Workforce identity | Joiner/mover/leaver automation |
| Directory services | AD, LDAP, Entra, Okta directory |
| Authorization | RBAC, ABAC, ReBAC, policy-as-code |

### 5.5 Data Security & Cryptography

| Category | What It Is |
|---|---|
| DLP | Data loss prevention across channels |
| Data classification | Automated labeling and tagging |
| Encryption & tokenization | Field-level, vault, format-preserving |
| Key management | KMS, HSM, BYOK, HYOK |
| PKI & certificate lifecycle | CA, ACME, CLM, expiry automation |
| Secrets management | Vault, dynamic secrets, rotation |
| Post-quantum migration | Crypto inventory, hybrid TLS, PQC rollout |
| Secure enclaves | TEE orchestration, confidential computing |
| Data masking & test data | De-identification for non-prod |
| Data access governance | Entitlement review, least privilege |

### 5.6 Detection, Response & Threat Intelligence

| Category | What It Is |
|---|---|
| SIEM | Log correlation, detection rules |
| SOAR | Playbooks, automation, case management |
| Threat intelligence platforms | IOC management, feeds, STIX/TAXII |
| Dark web monitoring | Credential and leak monitoring |
| Deception / honeypots | Decoys, canary tokens, breadcrumbs |
| Digital forensics & IR | DFIR tooling, malware analysis |
| Attack surface management | External exposure discovery |
| Breach & attack simulation | BAS, adversary emulation |
| Security analytics | UEBA, risk scoring |
| Cyber threat hunting | Hypothesis-driven hunt tooling |

### 5.7 OT, Embedded & Cyber-Physical Security

| Category | What It Is |
|---|---|
| ICS/SCADA security | Purdue-model monitoring, asset inventory |
| IEC 62443 compliance | Zones, conduits, SL assessments |
| Embedded device security | Secure boot, signed firmware, OTA |
| Automotive cybersecurity | ISO/SAE 21434, CSMS, SUMS |
| Medical device security | IEC 62304, premarket cyber review |
| Avionics security | DO-326A/DO-356A airworthiness security |
| Drone & UAS security | Command link integrity, anti-spoof |
| Robot security | ROS 2 SROS2, DDS security, attestation |
| Satellite & space cyber | Ground segment hardening, TT&C protection |
| Supply chain hardware trust | Counterfeit detection, provenance |

### 5.8 GRC, Compliance & Audit Automation

| Category | What It Is |
|---|---|
| GRC platforms | Risk, control, obligation management |
| Compliance automation | Continuous control monitoring |
| Framework mapping | Crosswalks across NIST, ISO, SOC 2, CMMC |
| Audit management | Workpapers, evidence, findings |
| Policy management | Authoring, attestation, review cycles |
| Vendor risk management | Third-party assessments, questionnaires |
| Risk quantification | FAIR, cyber risk scoring |
| Regulatory change management | Horizon scanning, obligation tracking |
| Privacy compliance | DPIA, ROPA, DSAR automation |
| ESG & disclosure controls | CSRD, ISSB, SEC climate reporting |

### 5.9 Offensive, Adversarial & Security Research

| Category | What It Is |
|---|---|
| Exploit development | Vulnerability research, PoC tooling |
| Red team C2 frameworks | Adversary simulation infrastructure |
| Phishing simulation | Awareness testing campaigns |
| Social engineering tooling | Pretexting, OSINT recon |
| Vulnerability research platforms | Bug bounty, disclosure management |
| Malware sandboxing | Detonation and behavioral analysis |
| Reverse engineering | Disassemblers, decompilers, debuggers |

### 5.10 AI Security

| Category | What It Is |
|---|---|
| Prompt injection defense | Input/output guardrails |
| Model scanning | Malicious model and pickle detection |
| Adversarial robustness testing | Evasion and perturbation testing |
| Data poisoning detection | Training data integrity |
| Model extraction defense | Rate limiting, watermarking |
| AI red teaming | Jailbreak and abuse testing |
| AI SBOM | Model, dataset, dependency inventory |
| Agent security | Tool-use sandboxing, permission scoping |

---

## 6. Identity, Privacy & Data Protection

### 6.1 Consumer & Customer Identity

| Category | What It Is |
|---|---|
| CIAM platforms | Registration, login, consent, profile |
| Identity verification (IDV) | Document, biometric, liveness checks |
| Age verification | Regulatory age gates, minors |
| Account recovery & fraud | Account takeover prevention |
| Progressive profiling | Frictionless data capture |
| Consent & preference management | Granular opt-ins, purpose tracking |

### 6.2 Privacy Engineering

| Category | What It Is |
|---|---|
| Consent management platforms | Cookie banners, TCF, GPC |
| DSAR automation | Subject request intake and fulfillment |
| Data mapping & ROPA | Processing activity inventories |
| DPIA tooling | Risk assessment workflows |
| Anonymization & pseudonymization | k-anonymity, differential privacy |
| Data retention & deletion | Policy-driven lifecycle |
| Cross-border transfer tooling | SCCs, adequacy, transfer impact |
| Data clean rooms | Privacy-preserving joint analytics |
| Privacy-preserving computation | MPC, homomorphic encryption, federated analytics |

---

## 7. AI, ML & Data Science

### 7.1 Model Development & Training

| Category | What It Is |
|---|---|
| Experiment tracking | Runs, metrics, artifacts, comparisons |
| Distributed training | Multi-node orchestration, checkpointing |
| Hyperparameter optimization | Sweeps, Bayesian optimization |
| Feature stores | Online/offline feature serving |
| Training data platforms | Dataset versioning, lineage |
| AutoML | Model search, feature engineering automation |
| Foundation model training | Pretraining pipelines, data mixing |
| Fine-tuning & alignment | SFT, RLHF, DPO, LoRA |
| Distillation & compression | Pruning, quantization, student models |
| Model evaluation | Benchmarks, evals, regression suites |

### 7.2 MLOps, Serving & Inference

| Category | What It Is |
|---|---|
| Model registry | Versioning, stage transitions, approvals |
| Model serving | Online inference, batching, autoscaling |
| Inference gateways | Routing, caching, cost control |
| GPU orchestration | Fractional GPUs, MIG, cluster scheduling |
| Model monitoring | Drift, data quality, latency, skew |
| Shadow & canary deployment | Safe rollout of models |
| A/B experimentation for models | Online evaluation |
| Edge inference runtimes | TensorRT, ONNX Runtime, TFLite, NPU compilers |
| Model compilation | Graph optimization, quantization toolchains |
| Batch scoring | Offline inference pipelines |

### 7.3 Data Labeling & Annotation

| Category | What It Is |
|---|---|
| Labeling platforms | Image, video, text, audio, 3D annotation |
| Active learning | Uncertainty sampling, labeling prioritization |
| QA & consensus | Inter-annotator agreement, adjudication |
| Synthetic data generation | Simulation-derived training data |
| Data curation & filtering | Deduplication, quality scoring |
| Human-in-the-loop workflows | Review queues, escalation |

### 7.4 Generative AI & Agents

| Category | What It Is |
|---|---|
| LLM gateways | Multi-model routing, caching, fallback |
| RAG frameworks | Retrieval pipelines, chunking, reranking |
| Agent frameworks | Tool use, planning, multi-agent orchestration |
| Vector & retrieval infra | Embedding stores, hybrid search |
| Guardrails & safety filters | Content policy, PII redaction |
| Evaluation & red teaming | Hallucination, jailbreak, bias testing |
| Prompt management | Versioning, templates, testing |
| Fine-tuning services | Managed customization |
| Synthetic content detection | AI-generated media detection |
| Cost & token observability | Usage attribution, spend controls |

### 7.5 Physical AI & Robot Learning

| Category | What It Is |
|---|---|
| Robot data collection platforms | Teleop, demonstrations, fleet logs |
| Dataset curation for robotics | Episode filtering, labeling, replay |
| World models | Predictive environment models |
| Vision-language-action models | VLA policies for manipulation/nav |
| Simulation for robot learning | Domain randomization, sim-to-real |
| Imitation learning tooling | Behavior cloning, diffusion policy |
| RL training infrastructure | Environments, rollouts, reward design |
| Evaluation for embodied AI | Task success, robustness, safety |

### 7.6 AI Governance & Assurance

| Category | What It Is |
|---|---|
| AI governance platforms | Inventory, risk classification, approvals |
| Model cards & documentation | Intended use, limitations, metrics |
| AI risk management | NIST AI RMF, ISO 42001 alignment |
| Bias & fairness testing | Subgroup performance analysis |
| Explainability | Feature attribution, counterfactuals |
| AI audit & assurance | Independent evaluation, attestation |
| Regulatory compliance (EU AI Act) | Risk tiers, conformity, documentation |
| Human oversight tooling | Escalation, override, review logs |

---

## 8. Robotics, Autonomy & Physical AI

### 8.1 Robot Middleware & Communications

| Category | What It Is |
|---|---|
| ROS 2 ecosystem | Nodes, DDS, launch, tooling |
| micro-ROS | Microcontroller-grade ROS 2 |
| DDS / RTPS middleware | Real-time pub/sub, QoS, security |
| Zenoh | Pub/sub/query protocol for edge robotics |
| LCM | Lightweight communications marshalling |
| MAVLink | Drone autopilot telemetry/command |
| DroneCAN / UAVCAN | CAN-based drone peripheral bus |
| SROS2 | ROS 2 security, enclaves, permissions |
| Time synchronization | PTP, gPTP, hardware timestamping |
| Deterministic middleware | Real-time scheduling, bounded latency |

### 8.2 Perception & Navigation

| Category | What It Is |
|---|---|
| SLAM | LiDAR/visual SLAM, pose graphs |
| Localization | Map matching, AMCL, relocalization |
| Mapping | Occupancy grids, 3D reconstruction, HD maps |
| Sensor fusion | Kalman, factor graphs, multi-modal fusion |
| Depth & stereo | Stereo matching, monocular depth |
| Object detection pipelines | 2D/3D detection, segmentation |
| Tracking | Multi-object tracking, target custody |
| GNSS-denied navigation | VIO, terrain-relative, celestial, alt-PNT |
| Visual-inertial odometry | VIO pipelines, calibration |
| Radar/LiDAR processing | Point cloud filtering, ground segmentation |
| Perception benchmarking | Dataset evals, coverage analysis |

### 8.3 Planning, Control & Autonomy

| Category | What It Is |
|---|---|
| Motion planning | Global planners, RRT, optimization |
| Trajectory optimization | MPC, minimum-snap, TO |
| Whole-body control | Legged, humanoid, mobile manipulators |
| Behavior trees | Mission logic, task trees |
| State machines & autonomy frameworks | Mission orchestration |
| Swarm coordination | Task allocation, formation, mesh |
| Multi-agent planning | Cooperative autonomy, deconfliction |
| Teleoperation platforms | Remote control, latency compensation |
| Supervised autonomy | Human-on-the-loop oversight |
| Fleet learning | Cross-fleet policy improvement |

### 8.4 Manipulation & Skills

| Category | What It Is |
|---|---|
| Grasp planning | Grasp synthesis, affordance models |
| Skill frameworks | Reusable manipulation skills |
| Teach-by-demonstration | Programming by example |
| Motion primitives | Modular trajectory libraries |
| Force/tactile control | Compliant manipulation, impedance |
| Task generalization | Zero-shot/few-shot skill transfer |
| End-effector management | Tool changing, gripper control |

### 8.5 Fleet Management & Orchestration

| Category | What It Is |
|---|---|
| Fleet management platforms | Task allocation, routing, charging |
| Traffic management | Deadlock resolution, zones, right-of-way |
| Open-RMF | Multi-fleet interoperability framework |
| VDA 5050 | AGV/AMR fleet controller protocol |
| Fleet observability | Health, utilization, incident response |
| Remote assistance | Human takeover for edge cases |
| Dispatch & scheduling | Job assignment, SLA optimization |
| Digital twin for fleets | Site modeling, capacity planning |
| Robot-as-a-Service billing | Usage metering, subscription billing |

### 8.6 Robot Safety & Certification

| Category | What It Is |
|---|---|
| Functional safety software | IEC 61508, ISO 13849, SIL/PL |
| Industrial robot safety | ISO 10218, ISO/TS 15066 cobots |
| Mobile robot safety | ISO 3691-4, ANSI/RIA R15.06 |
| Safety-certified control | Certified runtime, safety PLC |
| Runtime assurance | Simplex, shielding, monitors |
| Out-of-distribution detection | Uncertainty, novelty detection |
| Safety cases & assurance | Structured arguments, evidence |
| Certification tooling | CE, UKCA, UL, FCC, EMC documentation |

### 8.7 Robot Data, Simulation & Test

| Category | What It Is |
|---|---|
| Robot logging & replay | Bag files, event logs, black boxes |
| Robot simulation | Gazebo, Isaac Sim, physics engines |
| Scenario generation | Edge-case and coverage testing |
| HIL / SIL / MIL | Hardware/software/model-in-loop |
| Digital twin for robots | Commissioning, predictive maintenance |
| Test farms | Physical range and proving ground ops |
| Robot app stores | Skill/payload marketplaces |

### 8.8 Multi-Domain Autonomy

| Category | What It Is |
|---|---|
| UAS autonomy | Flight stacks, mission autonomy |
| UGV autonomy | Ground navigation, convoying |
| USV/UUV autonomy | Maritime COLREGs, underwater nav |
| Counter-UAS software | Detection, tracking, mitigation |
| Loitering munition software | Terminal guidance, target selection |
| Manned-unmanned teaming | Crewed-uncrewed collaboration |
| Loyal wingman software | CCA mission autonomy |
| Swarm C2 | Multi-agent command and control |
| Autonomous logistics | Resupply, convoy, last-mile |

---

## 9. Embedded, OS, Firmware & Real-Time Systems

### 9.1 Operating Systems

| Category | What It Is |
|---|---|
| Desktop & server OS | Windows, Linux distros, macOS |
| Mobile OS | Android, iOS |
| Embedded Linux | Yocto, Buildroot, Ångström |
| Real-time OS (RTOS) | FreeRTOS, Zephyr, VxWorks, QNX, ThreadX, NuttX |
| Safety-certified RTOS | DO-178C, IEC 61508 certified kernels |
| Separation kernels | ARINC 653, PikeOS, Jailhouse |
| Robotics OS | ROS 2 on Linux/RTOS, micro-ROS |
| Automotive OS | AUTOSAR Classic/Adaptive, AAOS, QNX |
| Space flight software | cFS, F', RTEMS, VxWorks |
| Unikernels & library OS | MirageOS, Unikraft |

### 9.2 Hypervisors & Virtualization

| Category | What It Is |
|---|---|
| Type 1 hypervisors | ESXi, Xen, Hyper-V, KVM |
| Type 2 hypervisors | VirtualBox, VMware Workstation |
| MicroVMs | Firecracker, Cloud Hypervisor |
| Mixed-criticality hypervisors | Automotive/avionics consolidation |
| Container VMs | Kata Containers, gVisor |
| GPU virtualization | vGPU, MIG, SR-IOV |
| Embedded hypervisors | Real-time partitioning |

### 9.3 Firmware, Boot & Device Management

| Category | What It Is |
|---|---|
| Bootloaders | U-Boot, UEFI, coreboot |
| Secure boot & measured boot | Chain of trust, attestation |
| BSP & device drivers | Board support packages |
| Firmware update (OTA) | A/B updates, rollback, delta updates |
| Device fleet management | Provisioning, config, telemetry |
| Embedded security | Secure elements, root of trust |
| JTAG/SWD debug tooling | Hardware debug, trace |
| Emulation & simulation | QEMU, Renode, emulators |

### 9.4 Industrial & Field Protocols

| Category | What It Is |
|---|---|
| OPC UA | Industrial interoperability and information models |
| Modbus | Legacy serial/TCP industrial protocol |
| PROFINET / EtherNet/IP | Industrial Ethernet protocols |
| EtherCAT | Deterministic motion bus |
| CAN / CAN-FD / J1939 | Vehicle and machine bus protocols |
| BACnet / KNX / LonWorks | Building automation protocols |
| DNP3 / IEC 61850 / IEC 60870 | Utility and substation protocols |
| MQTT / Sparkplug | Lightweight industrial messaging |
| IEC 61131 / PLCopen | PLC programming standards |
| Time-sensitive networking | Deterministic Ethernet profiles |

---

## 10. Simulation, Digital Twin & Testing

### 10.1 Engineering & Physics Simulation

| Category | What It Is |
|---|---|
| FEA / structural | Stress, modal, fatigue, crash |
| CFD / thermal | Fluid, heat, electronics cooling |
| Multibody dynamics | Kinematics, vehicle dynamics |
| Electromagnetic / RF | Antenna, SI/PI, EMC |
| Circuit simulation | SPICE, mixed-signal |
| Process simulation | Chemical, refining, pharma |
| Materials simulation | Molecular, atomistic, DFT |
| Optical simulation | Ray tracing, photonics |
| Acoustic & vibration | NVH, sonar, ultrasound |
| Co-simulation | Coupled multi-domain solvers |

### 10.2 Mission, Wargaming & Operations Simulation

| Category | What It Is |
|---|---|
| Mission-level simulation | Campaign, force-on-force |
| Wargaming platforms | Interactive, seminar, AI-driven |
| Synthetic environments | Terrain, weather, sensor simulation |
| Human-in-the-loop simulators | Crew, pilot, gunnery training |
| Range instrumentation & scoring | T&E data capture |
| Threat emulation | Adversary AI, EW effects |
| Logistics simulation | Supply, depot, sustainment |
| Traffic & crowd simulation | Evacuation, urban movement |

### 10.3 Digital Twin Platforms

| Category | What It Is |
|---|---|
| Plant & process twins | Asset models, optimization |
| Building twins | Operations, energy, space |
| Infrastructure twins | Bridges, grids, pipelines |
| Product twins | Configuration, as-built, service history |
| Fleet twins | Utilization, maintenance forecasting |
| Twin data integration | IoT, historian, CAD, GIS federation |
| Simulation-driven twins | What-if, predictive maintenance |

### 10.4 Test, Verification & Certification

| Category | What It Is |
|---|---|
| Test management | Cases, plans, traceability |
| Requirements management | DOORS, Jama, Polarion |
| MBSE | SysML, architecture modeling |
| Model-in-the-loop | Control model validation |
| Software-in-the-loop | Firmware/SW validation |
| Hardware-in-the-loop | Real controller test rigs |
| Environmental testing | Thermal, vibration, EMC chambers |
| Airworthiness & certification | DO-178C, DO-254, ARP4754A |
| Safety assessment | FHA, FMEA, FTA, DAL assignment |
| Cyber certification | RMF, ATO, CMMC, FedRAMP |

---

## 11. Financial Software

### 11.1 Banking & Lending

| Category | What It Is |
|---|---|
| Core banking | Deposits, loans, ledgers, servicing |
| Digital banking | Mobile/web banking, neobank cores |
| Loan origination | Application, underwriting, decisioning |
| Loan servicing | Payments, escrow, collections |
| Credit decisioning | Scorecards, ML underwriting, alt data |
| BaaS / embedded finance | Ledger-as-a-service, banking APIs |
| Treasury management | Cash, liquidity, FX, hedging |
| Trade finance | Letters of credit, SCF |
| Fraud detection | Real-time scoring, device intelligence |
| AML / KYC / KYB | Screening, monitoring, beneficial ownership |
| Bank regulatory reporting | Call reports, Basel, liquidity |
| Collections & recovery | Delinquency workflows, settlement |
| Mortgage & mortgage servicing | Origination, servicing, escrow |
| Commercial lending | Covenant monitoring, portfolio risk |
| Credit unions & community banks | Core, compliance, member servicing |

### 11.2 Payments

| Category | What It Is |
|---|---|
| Card processing | Acquiring, issuing, authorization |
| Payment orchestration | Routing, retries, reconciliation |
| Real-time payments | RTP, FedNow, instant rails |
| ACH & batch payments | NACHA, SEPA, bulk rails |
| Cross-border payments | FX, correspondent, remittance |
| Payment gateways | Online checkout, tokenization |
| Merchant acquiring | POS, terminal management |
| Billing & invoicing | Invoicing, dunning, collections |
| Subscription billing | Usage, seats, entitlements |
| Dispute & chargeback management | Evidence, representment |
| Payment fraud & risk | 3DS, scoring, velocity rules |
| Reconciliation | Matching, exceptions, break management |
| Stablecoin & CBDC rails | Issuance, redemption, programmability |

### 11.3 Capital Markets & Trading

| Category | What It Is |
|---|---|
| OMS | Order management and routing |
| EMS | Multi-broker execution, algos |
| Portfolio management systems | Positions, P&L, attribution |
| Market risk systems | VaR, stress, scenario |
| Credit & counterparty risk | Exposure, CVA, XVA |
| Derivatives pricing | Pricing libraries, curves, XVA |
| Market data platforms | Terminals, feeds, reference data |
| Low-latency infrastructure | Colocation, kernel bypass, FPGA |
| Algorithmic trading frameworks | Backtesting, execution algos |
| Clearing & settlement | Post-trade, margin, collateral |
| Trade surveillance | Market abuse, comms surveillance |
| Pre-trade compliance | Restricted lists, limits, best ex |
| Prime brokerage | Financing, securities lending |
| Custody & asset servicing | Safekeeping, corporate actions |
| Fund administration | NAV, transfer agency, investor onboarding |
| Index & benchmark administration | Calculation, governance |
| Securities lending & repo | Inventory, collateral, recalls |

### 11.4 Financial Risk & Regulatory

| Category | What It Is |
|---|---|
| ALM & liquidity | LCR/NSFR, FTP, balance sheet |
| Stress testing | CCAR, DFAST, scenario expansion |
| Model risk management | Validation, inventory, governance |
| Regulatory reporting | XBRL, MiFID, EMIR, SFTR, CSDR |
| Collateral management | Eligibility, optimization, margining |
| Credit risk | PD/LGD/EAD, IFRS 9, CECL |
| Operational risk | Loss events, RCSA, KRIs |
| Financial crime compliance | AML, sanctions, transaction monitoring |
| Sanctions screening | List matching, fuzzy logic, disposition |
| Trade & transaction reporting | Timely, complete regulatory submissions |
| Capital & solvency | Basel III/IV, Solvency II, RBC |
| RegTech platforms | Obligation mapping, change management |

### 11.5 Insurance Software

| Category | What It Is |
|---|---|
| Policy administration | Quote, bind, issue, endorse |
| Claims management | FNOL, adjudication, subrogation |
| Underwriting workbench | Risk selection, pricing, appetite |
| Actuarial & reserving | Loss reserving, capital modeling |
| Catastrophe modeling | Exposure, event sets, loss estimation |
| Reinsurance platforms | Treaty/facultative, ceded management |
| Distribution & agency management | Brokers, MGAs, commissions |
| Billing & payments | Installments, agency bill, direct bill |
| Insurtech distribution | Embedded insurance, comparison |
| Parametric & index insurance | Trigger-based products |
| Fraud & SIU | Claims fraud analytics |
| Regulatory & reporting | IFRS 17, LDTI, statutory, RBC |
| Climate & cat risk analytics | Exposure, vulnerability, pricing |

### 11.6 Accounting, ERP & Corporate Finance

| Category | What It Is |
|---|---|
| General ledger & close | Consolidation, multi-entity, close automation |
| Accounts payable | Invoice capture, approvals, payments |
| Accounts receivable | Collections, cash application |
| Expense management | T&E capture, policy, reimbursement |
| Payroll & HCM finance | Payroll engines, tax withholding |
| ERP suites | Finance + supply chain + HR + manufacturing |
| FP&A | Driver-based models, scenario planning |
| Billing & revenue recognition | ASC 606 / IFRS 15 |
| Spend management | Procurement, P2P, vendor management |
| Lease accounting | ASC 842 / IFRS 16 |
| Audit & assurance software | Workpapers, analytics, continuous audit |
| Consolidation & reporting | Multi-GAAP, multi-currency, eliminations |
| Working capital optimization | DPO, DSO, cash forecasting |

### 11.7 Tax Software

| Category | What It Is |
|---|---|
| Corporate tax provision | ASC 740, tax reporting |
| Indirect tax | VAT, GST, sales tax, e-invoicing |
| Transfer pricing | Documentation, benchmarking |
| Individual tax | Filing, planning, e-filing |
| Tax compliance & reporting | Global minimum tax, Pillar Two |
| Withholding & information reporting | 1099, FATCA, CRS |
| Tax data & automation | Extraction, validation, audit trail |

### 11.8 Wealth & Asset Management

| Category | What It Is |
|---|---|
| Portfolio management | Allocation, rebalancing, reporting |
| Wealth management platforms | Advisory, planning, householding |
| Robo-advisory | Automated allocation and onboarding |
| Retirement & pensions | Recordkeeping, actuarial, compliance |
| Alternative assets | Private equity, real assets, fund ops |
| Performance attribution | Returns, exposures, benchmarks |
| Investor onboarding & KYC | Documentation, suitability |
| Reporting & statements | Client reporting, tax packets |

### 11.9 Crypto, Blockchain & Digital Assets

| Category | What It Is |
|---|---|
| Exchange platforms | Matching engines, order books |
| Custody & wallets | MPC custody, HSM, multisig |
| Staking & validator ops | Node operation, reward management |
| DeFi protocols | AMMs, lending, derivatives |
| Oracles & indexers | On-chain data feeds, indexing |
| On-chain analytics | Transaction tracing, entity labeling |
| Travel rule & KYT | Crypto compliance and monitoring |
| Tokenization & RWA | Security tokens, real-world assets |
| Stablecoin infrastructure | Issuance, redemption, reserves |
| Bridges & interoperability | Cross-chain messaging |
| NFT marketplaces | Minting, trading, royalties |
| DAO & treasury tooling | Governance, multisig, payroll |

### 11.10 Economic, Statistical & Public Finance Software

| Category | What It Is |
|---|---|
| Econometric modeling | Time series, panel, causal inference |
| Macro forecasting | Nowcasting, DSGE, VAR |
| National accounts & statistics | GDP, CPI, labor pipelines |
| Input-output & CGE models | Economy-wide impact modeling |
| Agent-based simulation | Market microsimulation |
| Central banking operations | RTGS, reserve management, policy ops |
| Fiscal & budget systems | Revenue forecasting, budget execution |
| Sovereign debt management | Issuance, auctions, redemption |
| Trade & customs analytics | Tariff modeling, HS classification |
| Public procurement | Tender publishing, bid evaluation |
| Sanctions & export screening (public) | List matching, license workflows |
| Development finance | Loan portfolio, impact measurement |
| Climate & energy economics | Carbon accounting, MRV, emissions modeling |
| Commodity & supply modeling | Food/energy security analytics |
| Statistical disclosure control | Privacy-preserving data release |

---

## 12. Legal, GRC & Regulatory Software

### 12.1 Legal Practice & Operations

| Category | What It Is |
|---|---|
| Practice management | Matters, time, billing, trust accounting |
| Legal billing & e-billing | Invoice submission, spend analytics |
| Legal intake & matter management | Requests, triage, assignment |
| Legal hold | Preservation notices, custodian tracking |
| Legal research | Case law, statutes, citators |
| Docket & court rules | Deadlines, filings, calendaring |
| Court filing & e-filing | Jurisdiction-specific submission |
| Court case management | Judges, clerks, calendars, documents |
| Conflicts & ethics | Conflict checks, waivers, compliance |
| Knowledge management | Precedents, clauses, playbooks |
| CLE & licensing | Continuing education tracking |

### 12.2 eDiscovery & Investigations

| Category | What It Is |
|---|---|
| eDiscovery platforms | Collection, processing, review, production |
| Document review & TAR | Technology-assisted review, analytics |
| Legal hold & preservation | Custodian, data source tracking |
| Forensics & collections | Mobile, cloud, endpoint collection |
| Investigation case management | Interviews, evidence, timelines |
| Whistleblower & ethics hotlines | Intake, triage, investigation |
| Redaction & production | Privilege logs, Bates numbering |

### 12.3 Contract Lifecycle Management

| Category | What It Is |
|---|---|
| CLM platforms | Authoring, negotiation, execution, renewal |
| Contract analytics | Clause extraction, obligation mining |
| Playbooks & clause libraries | Standard positions, fallbacks |
| Obligation management | Deliverables, renewals, compliance |
| E-signature | Execution, audit trail, identity |
| Vendor & third-party contracts | Risk, performance, renewals |

### 12.4 Compliance, GRC & Corporate Governance

| Category | What It Is |
|---|---|
| Enterprise GRC | Risk register, controls, obligations |
| Policy management | Authoring, attestation, review |
| Ethics & code of conduct | Training, certification, reporting |
| Anti-bribery & corruption | Third-party due diligence, FCPA |
| Whistleblower & case management | Intake, investigation, remediation |
| Board & entity management | Subsidiaries, resolutions, filings |
| Records management | Retention, disposition, legal hold |
| Regulatory change management | Horizon scanning, impact mapping |
| Audit management | Internal audit, findings, remediation |

### 12.5 Intellectual Property

| Category | What It Is |
|---|---|
| Patent prosecution | Docketing, filings, office actions |
| Patent analytics | Prior art, landscape, valuation |
| Trademark management | Portfolios, renewals, watch |
| IP docketing & annuities | Deadlines, payments, foreign agents |
| IP portfolio management | Valuation, licensing, strategy |
| Trade secret management | Classification, access, agreements |

### 12.6 Trade, Export Control & Sanctions

| Category | What It Is |
|---|---|
| Export control automation | ITAR/EAR classification, licenses |
| Denied party screening | Restricted lists, end-use checks |
| Sanctions compliance | Screening, monitoring, disposition |
| Customs & trade compliance | HS classification, declarations, FTZ |
| Duty & tariff management | Calculation, drawback, optimization |
| Trade agreement management | FTA eligibility, origin determination |
| Licensing & jurisdiction | Commodity jurisdiction, deemed exports |

### 12.7 ESG, Sustainability & Disclosure

| Category | What It Is |
|---|---|
| ESG data management | Metrics collection, assurance readiness |
| Carbon accounting | Scope 1/2/3, emissions factors |
| Sustainability reporting | CSRD, ISSB, GRI, SEC climate |
| Supply chain due diligence | Human rights, conflict minerals |
| Product compliance | RoHS, REACH, CBAM, packaging |
| Water & biodiversity reporting | TNFD, nature-related metrics |
| Double materiality assessment | Impact and financial materiality |

---

## 13. Defense, Intelligence & National Security Software

### 13.1 Command, Control & Battle Management

| Category | What It Is |
|---|---|
| C2 / battle management | Common operating picture, tasking, fires |
| C4ISR integration | Sensor-to-shooter fusion, data links |
| Air & missile defense C2 | Track management, engagement authority |
| Joint fires & targeting | Target nomination, CDE, ROE |
| Mission planning | Route, threat avoidance, ROE |
| Situational awareness | Blue force tracking, COP viewers |
| Combat identification | Friend/foe, PID, fusion |
| Airspace deconfliction | Manned/unmanned separation |
| Coalition interoperability | STANAG, MIP, federated C2 |
| Kill chain / kill web tools | Sensor-to-shooter orchestration |
| Decision support & COA | Course-of-action generation and analysis |

### 13.2 ISR & PED

| Category | What It Is |
|---|---|
| FMV exploitation | Full-motion video analysis, geolocation |
| SAR / GMTI processing | Radar exploitation |
| SIGINT / ELINT / COMINT | Emitter geolocation, classification |
| HUMINT case management | Source management, reporting |
| OSINT collection & analysis | Social, media, geospatial |
| GEOINT platforms | Imagery analysis, terrain, mapping |
| All-source fusion | Multi-INT correlation, knowledge graphs |
| Target tracking & custody | Multi-object tracking, handoff |
| Pattern-of-life analytics | Behavioral modeling, anomaly |
| Collection management | Sensor tasking and allocation |
| Cross-domain transfer | MLS data guards, dissemination |
| Battle damage assessment | Strike assessment, change detection |
| ATR | Automatic target recognition |
| Hyperspectral / multispectral analysis | Material and camouflage detection |

### 13.3 Autonomy & Unmanned Systems (Defense)

| Category | What It Is |
|---|---|
| Autonomy stacks | Perception, planning, control |
| Swarm / multi-agent coordination | Task allocation, formation, mesh |
| CCA / loyal wingman software | Manned-unmanned teaming |
| Teleoperation & GCS | Remote control, BVLOS |
| GNSS-denied navigation | VIO, terrain-relative, alt-PNT |
| Detect-and-avoid (DAA) | Airspace integration |
| Payload & stores management | Sensor/effector control |
| Weapons integration software | Release authority, interlocks |
| C-UAS software | Detection, tracking, mitigation |
| Loitering munition software | Terminal guidance, target selection |
| Maritime autonomy | COLREGs, USV/UUV mission planning |
| Convoy & leader-follower | Autonomous resupply |
| Acoustic & unattended ground sensors | Seismic, magnetic, acoustic networks |

### 13.4 Electronic Warfare & Spectrum

| Category | What It Is |
|---|---|
| EW mission software | Threat library, jamming control, EMCON |
| Spectrum management | Frequency deconfliction, tasking |
| SIGINT tasking & collection | Collection orchestration |
| Direction finding & geolocation | TDOA, FDOA, triangulation |
| Emitter identification | EOB, order of battle, fingerprinting |
| EW planning & modeling | Propagation, effects prediction |
| Counter-EW & anti-jam | Waveform agility, nulling |

### 13.5 Cyber, Cross-Domain & Classified Infrastructure

| Category | What It Is |
|---|---|
| Cross-domain solutions | Data guards, MLS, accreditation |
| Classified cloud & edge | IL4/IL5/IL6 environments |
| Tactical edge computing | DIL, disconnected operations |
| JADC2 / ABMS-style integration | Cross-service data fabrics |
| Zero-trust for defense | Microsegmentation, continuous verification |
| CMMC automation | Control mapping, assessment, evidence |
| Type 1 crypto management | Key distribution, crypto control |
| Post-quantum migration (defense) | Crypto inventory, hybrid rollout |
| Supply-chain security (defense) | SBOM, provenance, NDAA Section 889 |

### 13.6 Modeling, Simulation & Wargaming (Defense)

| Category | What It Is |
|---|---|
| Physics-based simulation | Flight, ballistics, hydrodynamics |
| Mission & campaign simulation | Force-on-force, campaign analysis |
| Wargaming platforms | Interactive, seminar, AI-driven |
| Digital twins (platform/depot) | Sustainment, configuration |
| Synthetic environments | Terrain, weather, sensor simulation |
| Threat emulation | Adversary AI, EW effects |
| T&E software | HIL/SIL, range instrumentation |
| Red team / adversary AI | Contested environment simulation |

### 13.7 Logistics, Sustainment & Acquisition

| Category | What It Is |
|---|---|
| Military logistics | Supply chain, depot, maintenance |
| Asset tracking / RFID | In-transit visibility, inventory |
| Predictive maintenance (mil) | Condition-based, RCM, health monitoring |
| Maintenance management | Work orders, parts, depot ops |
| Acquisition & contracting | Program management, cost estimation |
| Cost estimating | Should-cost, lifecycle cost models |
| Export control automation | License management, jurisdiction |
| FMS case management | Foreign military sales workflow |
| Obsolescence & DMSMS | Component lifecycle risk |
| Industrial base & surge | Mobilization, production capacity |

### 13.8 Training, Readiness & Human Systems

| Category | What It Is |
|---|---|
| Training & readiness management | Individual readiness, records |
| Simulators & serious games | Skills training, mission rehearsal |
| Personnel & force management | Manning, assignments, readiness |
| Human factors & human-machine teaming | Trust, workload, explainability |
| Lessons learned & knowledge management | Doctrine, AARs, repositories |
| Language & translation tools | Linguist support, MT, transcription |
| Biometrics & identity (defense) | Enrollment, matching, forensics |

### 13.9 Border, Homeland & Public Safety (Defense-Adjacent)

| Category | What It Is |
|---|---|
| Border surveillance | Sensor fusion, towers, drones |
| Maritime domain awareness | AIS, radar, dark vessel detection |
| Critical infrastructure protection | Monitoring, intrusion, response |
| Counter-IED & EOD software | Detection, defeat, exploitation |
| Forensics & exploitation | Cell phone, media, document exploitation |
| Incident command & emergency ops | ICS, EOC, resource management |
| Alerting & warning | IPAWS, WEA, sirens |

---

## 14. Space Software

### 14.1 Ground Segment & Mission Operations

| Category | What It Is |
|---|---|
| Mission control systems | TT&C, commanding, telemetry |
| Constellation operations | Fleet scheduling, anomaly management |
| Ground station management | Antenna scheduling, pass planning |
| Flight dynamics | Orbit determination, maneuver planning |
| Mission planning & scheduling | Tasking, contact planning |
| Spacecraft FDIR | Fault detection, isolation, recovery |
| Onboard autonomy | Autonomous tasking, safe modes |

### 14.2 Space Situational Awareness & Traffic

| Category | What It Is |
|---|---|
| SSA / tracking | Catalog maintenance, sensor fusion |
| Conjunction assessment | Collision risk, CDM processing |
| Maneuver planning | Avoidance and recovery |
| Debris & fragmentation modeling | Event analysis, propagation |
| Space traffic management | Coordination, deconfliction |
| RF interference monitoring | Spectrum situational awareness |

### 14.3 Payload, Remote Sensing & Earth Observation

| Category | What It Is |
|---|---|
| EO/IR payload processing | Image chain, calibration, products |
| SAR processing | Focusing, InSAR, change detection |
| Hyperspectral processing | Material identification, analytics |
| RF sensing payloads | SIGINT, AIS, ADS-B collection |
| Remote sensing platforms | Ortho, DEM, point cloud, photogrammetry |
| Change detection | Automated monitoring, alerting |
| Tasking & collection | Constellation scheduling, ordering |
| Data catalog & marketplace | Discovery, ordering, delivery APIs |
| Analytics & AI exploitation | Detection, classification, fusion |

### 14.4 PNT & Navigation

| Category | What It Is |
|---|---|
| GNSS augmentation | SBAS, GBAS, PPP, RTK |
| Anti-jam & anti-spoof | CRPA, signal authentication |
| Alternative PNT | Celestial, terrain, signals-of-opportunity |
| Timing distribution | Precise time, holdover, monitoring |
| Integrity & assurance | RAIM, ARAIM, monitoring networks |

### 14.5 Space Communications & Networking

| Category | What It Is |
|---|---|
| SATCOM resource management | Beam, power, frequency allocation |
| Modem & baseband control | Waveform management, virtualization |
| Optical / laser comms | ISL acquisition, pointing, tracking |
| DTN & delay-tolerant networking | Store-and-forward, BPv7 |
| Direct-to-device | NTN, D2D, roaming integration |
| Constellation mesh networking | Routing, handover, capacity |
| Ground gateway orchestration | Teleport, cloud, edge routing |

### 14.6 Space Security & Cyber

| Category | What It Is |
|---|---|
| Ground segment hardening | Zero trust, access control, monitoring |
| TT&C link security | Encryption, authentication, anti-spoof |
| Supply chain assurance | Component provenance, counterfeit |
| Mission assurance | Threat modeling, red teaming |
| Space cyber range | Training, evaluation environments |

---

## 15. Government & Public Sector Software

### 15.1 Case Management & Benefits

| Category | What It Is |
|---|---|
| Benefit eligibility systems | SNAP, TANF, Medicaid, housing |
| Case management (human services) | Intake, assessment, service plans |
| Child welfare systems | Investigation, placement, permanency |
| Child support enforcement | Case tracking, payments, enforcement |
| Unemployment insurance systems | Claims, adjudication, payments |
| Eligibility & enrollment | Integrated eligibility, renewals |
| Payment integrity | Improper payment detection, recovery |
| Fraud, waste & abuse analytics | Program integrity analytics |

### 15.2 Justice, Courts & Public Safety

| Category | What It Is |
|---|---|
| Court case management | Dockets, calendars, documents |
| E-filing & e-service | Filing, service, fees |
| Prosecutor & defender systems | Case tracking, discovery |
| Probation & parole | Supervision, risk, compliance |
| Corrections & inmate management | Custody, programs, release |
| Policing CAD & RMS | Dispatch, records, evidence |
| Body-worn camera management | Upload, redaction, retention |
| Digital evidence management | Chain of custody, discovery |
| Crime analytics & hot spots | Pattern analysis, forecasting |
| Early intervention systems | Risk flags, supervision |
| Use-of-force & complaint tracking | Transparency, accountability |
| Restorative justice & diversion | Program tracking, outcomes |

### 15.3 Emergency Management & Resilience

| Category | What It Is |
|---|---|
| EOC & incident management | ICS, resources, situation reporting |
| Alerting & warning | IPAWS, WEA, sirens, multi-channel |
| 911 / NG911 | Call handling, location, dispatch |
| Interoperable communications | P25, FirstNet, cross-agency radio |
| Preparedness & planning | Mitigation, exercises, THIRA |
| Recovery & grants management | Disaster assistance, reimbursement |
| Business continuity | COOP, dependency mapping |
| Infrastructure resilience | Risk, adaptation, hardening |

### 15.4 Digital Government & Constituent Services

| Category | What It Is |
|---|---|
| Digital identity for citizens | Login, verification, consent |
| Permitting & licensing | Applications, inspections, renewals |
| Tax administration systems | Filing, assessment, collections |
| Procurement & e-tendering | Tender publishing, bid evaluation |
| Grants management | Application, award, reporting |
| 311 & constituent CRM | Service requests, tracking, analytics |
| Open data portals | Publishing, APIs, transparency |
| Records & FOIA management | Requests, redaction, retention |
| Digital forms & signatures | Intake, workflow, accessibility |
| Government payments | Disbursements, fraud controls |

### 15.5 Civic, Community & Democratic Software

| Category | What It Is |
|---|---|
| Voter registration & election systems | Rolls, ballots, tabulation |
| Campaign software | Donor management, canvassing, compliance |
| Advocacy & organizing | Campaigns, petitions, volunteer management |
| Lobbying & disclosure | Registrations, reporting |
| Participatory budgeting | Proposal, voting, allocation |
| Public engagement | Comment, deliberation, surveys |
| Transparency & accountability | Dashboards, open records |
| Nonprofit & philanthropy | Grants, donors, impact reporting |

### 15.6 Public Health & Human Services

| Category | What It Is |
|---|---|
| Disease surveillance | Case reporting, syndromic, outbreak |
| Immunization registries | Scheduling, reminders, reporting |
| Vital records | Birth, death, marriage, certification |
| Registries | Cancer, trauma, registries, population |
| WIC & nutrition systems | Eligibility, benefits, redemption |
| Behavioral health systems | Assessments, care, billing |
| Aging & disability services | Assessment, care planning |
| Housing & homelessness systems | HMIS, Coordinated Entry |
| Workforce & TANF case management | Assessments, service tracking |

---

## 16. Healthcare & Life Sciences Software

### 16.1 Clinical & EHR

| Category | What It Is |
|---|---|
| EHR / EMR | Charting, orders, results, scheduling |
| Practice management | Scheduling, billing, claims |
| Ambulatory & specialty EHR | Cardiology, oncology, ortho, behavioral |
| Hospital information systems | ADT, orders, clinical documentation |
| Nursing & perioperative systems | OR, ICU, staffing, flowsheets |
| Clinical decision support | Alerts, pathways, order sets |
| Interoperability | FHIR, HL7 v2, HIE connectivity |
| Health information exchange | Cross-org record sharing |
| Patient portal & engagement | Records, messaging, scheduling |
| Telehealth platforms | Video visits, store-and-forward |
| Remote patient monitoring | Device integration, care protocols |

### 16.2 Revenue Cycle & Payer

| Category | What It Is |
|---|---|
| Revenue cycle management | Coding, billing, claims, collections |
| Claims management & adjudication | Payer claim processing |
| Eligibility & benefits verification | Real-time eligibility, coverage |
| Prior authorization | Submission, status, appeals |
| Denial management | Root cause, rework, prevention |
| Coding & CDI | ICD/CPT, clinical documentation integrity |
| Risk adjustment & HCC | Coding, submission, audits |
| Utilization management | Review, criteria, authorizations |
| Care management (payer) | Case management, outreach |
| Payment integrity | Fraud, waste, abuse detection |
| Value-based care platforms | Episodes, bundles, quality measures |

### 16.3 Imaging, Diagnostics & Devices

| Category | What It Is |
|---|---|
| PACS | Image storage, retrieval, viewing |
| DICOM & imaging workflows | Protocoling, routing, archiving |
| Radiology informatics | Reporting, AI triage, worklists |
| Cardiology & enterprise imaging | Multi-ology image management |
| Pathology & lab systems | LIS, digital pathology, slide scanning |
| AI diagnostics | Detection, triage, quantification |
| Device management | Fleet, calibration, regulatory |
| SaMD / SiMD platforms | Medical device software lifecycle |
| IEC 62304 compliance | Medical software safety processes |

### 16.4 Care Coordination & Population Health

| Category | What It Is |
|---|---|
| Care management | Risk stratification, care plans |
| Population health analytics | Cohorts, gaps in care, outcomes |
| Social determinants (SDOH) | Screening, referral, resource networks |
| Chronic disease management | Protocols, monitoring, coaching |
| Behavioral health platforms | Assessments, therapy, prescribing |
| Home & community care | Scheduling, mobile documentation |
| Long-term care & senior living | EHR, staffing, compliance |
| Hospice & palliative | Care planning, family communication |
| Transitions of care | Referrals, discharge, follow-up |

### 16.5 Pharmacy & Medication

| Category | What It Is |
|---|---|
| Pharmacy management | Dispensing, inventory, claims |
| E-prescribing | Orders, controlled substances, EPCS |
| Medication adherence | Reminders, refill, adherence analytics |
| Pharmacy automation | Robots, cabinets, workflow |
| Specialty pharmacy | Prior auth, benefits, patient support |
| Medication reconciliation | Cross-setting reconciliation |

### 16.6 Clinical Trials & Research

| Category | What It Is |
|---|---|
| CTMS | Trial management, site, subject tracking |
| EDC | Electronic data capture |
| RTSM / IRT | Randomization and supply management |
| ePRO / eCOA | Patient-reported outcomes |
| Decentralized trials | Telehealth, home visits, wearables |
| Site selection & feasibility | Data-driven site activation |
| Patient recruitment & retention | Engagement, diversity |
| Safety & pharmacovigilance | Adverse event intake, signal detection |
| Regulatory submissions | eCTD, publishing, eValidator |
| Clinical data analytics | Risk-based monitoring, quality |

### 16.7 Genomics, Omics & Discovery

| Category | What It Is |
|---|---|
| LIMS | Sample tracking, lab workflows |
| ELN | Electronic lab notebooks |
| Cheminformatics | Compound registration, SAR |
| Bioinformatics pipelines | NGS, variant calling, annotations |
| Proteomics & metabolomics | Mass spec data analysis |
| Multi-omics integration | Cross-layer analytics |
| Molecular modeling | Docking, simulation, generative design |
| Biobanking | Sample lifecycle, consent |
| Lab automation | Liquid handling, scheduling, integration |
| High-content screening | Assay image analysis |

### 16.8 Regulatory, Quality & Compliance

| Category | What It Is |
|---|---|
| QMS (life sciences) | CAPA, deviations, change control |
| Document management | Controlled documents, training |
| Validation & CSV | GAMP 5, 21 CFR Part 11, Annex 11 |
| Serialization & traceability | DSCSA, FMD, UDI |
| Pharmacovigilance | ICSR processing, submissions |
| IDMP & xEVMPD | Regulatory data management |
| Submission publishing | eCTD, regional submissions |
| Inspection readiness | Audit trails, evidence |

### 16.9 Public Health, Epidemiology & Veterinary

| Category | What It Is |
|---|---|
| Epidemiology platforms | Surveillance, modeling, contact tracing |
| Outbreak response | Case management, lab coordination |
| Immunization systems | Registries, reminders, coverage |
| Global health & LMIC | mHealth, CHW tools, supply chains |
| Veterinary practice management | Scheduling, records, billing |
| Animal health surveillance | Herd health, disease reporting |

---

## 17. Education & Learning Software

### 17.1 K-12 & Higher Education

| Category | What It Is |
|---|---|
| Student information systems | Enrollment, grades, attendance |
| Learning management systems | Course delivery, assignments, grades |
| Higher ed ERP | Finance, HR, financial aid, advancement |
| Admissions & CRM | Recruitment, applications, yield |
| Financial aid & FAFSA | Eligibility, packaging, disbursement |
| Registrar & scheduling | Courses, rooms, transcripts |
| Student success analytics | Retention, early alerts, advising |
| Accessibility & compliance | WCAG, Section 508, accommodations |
| Campus safety & Title IX | Clery, incident reporting |

### 17.2 Learning Platforms & Content

| Category | What It Is |
|---|---|
| Adaptive learning | Personalized pacing and content |
| Tutoring platforms | On-demand and AI tutoring |
| Assessment & proctoring | Testing, integrity, accommodation |
| Plagiarism & AI detection | Similarity, authorship analysis |
| Content authoring | Courseware, interactive content |
| OER & repositories | Open educational resources |
| Microlearning & LXP | Bite-size, skills-based learning |
| Simulation & VR/AR learning | Labs, clinical, technical training |
| Language learning | Courses, speech, conversation practice |
| Test prep | Standardized test preparation |

### 17.3 Workforce, Corporate & Skills

| Category | What It Is |
|---|---|
| Corporate LMS / LXP | Compliance, skills, career paths |
| Skills & competency management | Taxonomy, assessments, gaps |
| Apprenticeship & CTE platforms | Work-based learning, tracking |
| Credentialing & digital badges | Verifiable credentials, wallets |
| Job matching & career platforms | Skills-based matching |
| Coaching & mentoring platforms | Sessions, goals, feedback |

### 17.4 Research, Libraries & Academic Administration

| Category | What It Is |
|---|---|
| Research administration | Grants, IRB, effort reporting |
| Lab & core facility management | Equipment booking, billing |
| Library management systems | Catalog, circulation, discovery |
| Repository & publishing platforms | Institutional repositories |
| Research analytics | Bibliometrics, collaboration networks |
| Academic integrity & misconduct | Case management, policies |

---

## 18. Manufacturing & Industrial Software

### 18.1 Production & MES/MOM

| Category | What It Is |
|---|---|
| MES | Production tracking, genealogy, OEE |
| MOM | Manufacturing operations management |
| SCADA | Supervisory control and data acquisition |
| DCS | Distributed control for process plants |
| HMI | Operator interfaces and visualization |
| Historians | Time-series process data |
| Batch & recipe management | Batch records, eBR, MBR |
| APS / finite scheduling | Capacity-constrained scheduling |
| WIP tracking | Work-in-process visibility |
| OEE & downtime analytics | Performance monitoring |
| Energy management (industrial) | Consumption, optimization |

### 18.2 Quality & Regulatory Compliance

| Category | What It Is |
|---|---|
| QMS | CAPA, NCR, deviations, change control |
| SPC / SQC | Statistical process control |
| LIMS | Lab sample and test management |
| Validation & CSV | GAMP, Part 11, Annex 11 |
| Data integrity | ALCOA+, audit trails |
| Serialization & traceability | UDI, track and trace |
| FMEA / FMECA | Failure mode analysis |
| Control plans & PPAP | Automotive/industrial quality |
| Inspection & metrology | CMM, gauging, calibration |
| GxP compliance | GMP, GLP, GDP |

### 18.3 PLM, Engineering & Design

| Category | What It Is |
|---|---|
| PLM | BOM, change management, configuration |
| PDM | CAD data management, revisions |
| CAD (MCAD) | SolidWorks, Creo, NX, CATIA |
| ECAD / PCB design | Altium, KiCad, Cadence, Mentor |
| CAE / FEA / CFD | Structural, thermal, fluid simulation |
| MBSE | SysML, architecture, requirements |
| Requirements management | DOORS, Jama, Polarion |
| Configuration management | Variants, options, effectivity |
| Digital mockup & DMU | Clash, tolerance, review |
| CAM | CNC programming, toolpath generation |
| Additive manufacturing software | Slicing, supports, build prep |

### 18.4 Automation, Robotics & Integration

| Category | What It Is |
|---|---|
| PLC programming | IEC 61131, ladder, structured text |
| Robot programming | Offline programming, teach pendants |
| Machine vision | Inspection, guidance, OCR |
| Cobot & AMR integration | Fleet and cell orchestration |
| Conveyor & AS/RS control | Material handling control |
| Virtual commissioning | Simulation before deployment |
| Industrial IoT platforms | Device connectivity, analytics |
| Edge gateways | Protocol translation, local processing |

### 18.5 Maintenance, Reliability & Assets

| Category | What It Is |
|---|---|
| CMMS | Work orders, PM, parts |
| EAM | Asset lifecycle management |
| Predictive maintenance | Condition monitoring, anomaly |
| Reliability engineering | RCM, FMEA, RCA |
| Vibration & thermography analytics | Condition diagnostics |
| Lubrication & oil analysis | Condition monitoring |
| Spare parts optimization | Inventory, criticality |
| Turnaround & shutdown management | Planning, execution, lessons |

### 18.6 Process Safety, HSE & Environment

| Category | What It Is |
|---|---|
| Process safety management | PSM, PHA, HAZOP, LOPA |
| Safety instrumented systems | SIL assessment, SIS lifecycle |
| Alarm management | Rationalization, suppression |
| Management of change | MOC workflows |
| Incident management & investigation | Reporting, RCA, CAPA |
| HSE management | Permits, training, audits |
| Emissions & environmental monitoring | Continuous monitoring, reporting |
| Industrial hygiene | Exposure, sampling, compliance |

### 18.7 Semiconductor & Electronics Manufacturing

| Category | What It Is |
|---|---|
| EDA | Chip design, verification, physical design |
| Fab MES | Wafer tracking, recipe, yield |
| Yield & defect analytics | Excursion detection, root cause |
| Test & ATE software | Test program, data analysis |
| Packaging & OSAT systems | Assembly, test, traceability |
| Fab scheduling | Dispatch, capacity, cycle time |
| Supply chain & export controls | Materials, equipment, compliance |
| Reliability & qualification | Automotive, industrial grades |
| Counterfeit & provenance | Authentication, inspection |

---

## 19. Supply Chain, Logistics & Procurement Software

### 19.1 Planning & Optimization

| Category | What It Is |
|---|---|
| S&OP / IBP | Integrated business planning |
| Demand planning | Forecasting, sensing, consensus |
| Supply planning | Capacity, constraints, netting |
| Inventory optimization | Safety stock, multi-echelon |
| Network design | Facility location, flow optimization |
| MRP / DRP | Material and distribution requirements |
| Production planning | Capacity, sequencing, ATP |
| Supply chain analytics | KPIs, root cause, simulation |

### 19.2 Procurement & Sourcing

| Category | What It Is |
|---|---|
| P2P suites | Requisition to pay |
| Sourcing & RFx | Events, auctions, evaluation |
| Supplier management (SRM) | Onboarding, performance, risk |
| Contract management (procurement) | CLM for suppliers |
| Spend analytics | Classification, savings, maverick |
| Supplier risk & ESG | Financial, geopolitical, compliance |
| Direct materials sourcing | BOM-linked procurement |
| Tail spend management | Long-tail automation |

### 19.3 Warehouse & Fulfillment

| Category | What It Is |
|---|---|
| WMS | Receiving, putaway, picking, shipping |
| WES / WCS | Warehouse execution and control |
| Warehouse robotics orchestration | AMR, AS/RS, goods-to-person |
| Slotting optimization | Layout, placement, travel |
| Labor management | Standards, scheduling, productivity |
| Yard management (YMS) | Trailers, docks, gates |
| Returns management | RMA, disposition, refurb |
| Inventory accuracy | Cycle counting, RFID, drones |

### 19.4 Transportation & Freight

| Category | What It Is |
|---|---|
| TMS | Planning, execution, settlement |
| Fleet management | Telematics, maintenance, compliance |
| Routing & dispatch | Dynamic routing, optimization |
| Last-mile delivery | Route, proof of delivery, customer comms |
| Freight brokerage | Matching, rates, settlement |
| Carrier management | Onboarding, performance, contracts |
| Visibility platforms | Track and trace, ETA, exceptions |
| Dock & appointment scheduling | Gate, dock, yard coordination |
| Parcel & shipping | Rating, labeling, manifests |

### 19.5 Trade, Customs & Global Trade

| Category | What It Is |
|---|---|
| Global trade management | Classification, screening, declarations |
| Customs filing | Import/export entries, brokers |
| Duty & tariff management | Calculation, drawback, optimization |
| Free trade zone (FTZ) systems | Inventory, admissions, reporting |
| Denied party & sanctions screening | Restricted party checks |
| Trade agreement management | Origin, FTA eligibility |
| Export licensing | ITAR/EAR workflows |

### 19.6 Traceability, Visibility & Quality

| Category | What It Is |
|---|---|
| Serialization & track and trace | Unit-level traceability |
| Cold chain monitoring | Temperature, excursion, compliance |
| Food safety & traceability | FSMA, recall, supplier verification |
| Pharma serialization | DSCSA, FMD compliance |
| Provenance & chain of custody | Blockchain, certificates |
| Supplier quality | Audits, PPAP, corrective actions |
| Recall & withdrawal management | Notification, recovery |

---

## 20. Energy, Utilities & Climate Software

### 20.1 Grid & Utility Operations

| Category | What It Is |
|---|---|
| EMS | Generation dispatch, market operations |
| DMS | Distribution management, outage |
| OMS | Outage management and restoration |
| ADMS | Integrated distribution operations |
| SCADA (utility) | Substation and field control |
| Protection & relaying software | Settings, coordination, event analysis |
| Grid analytics | Losses, voltage, hosting capacity |
| Vegetation management | LiDAR, work planning, risk |
| Wildfire risk & PSPS | Risk modeling, de-energization |
| Workforce & mobile field ops | Crew dispatch, work orders |
| AMI head-end | Meter data collection |
| MDM | Meter data management and billing |

### 20.2 Energy Markets, Trading & Risk

| Category | What It Is |
|---|---|
| ETRM | Trading, scheduling, risk, settlement |
| Market management systems | ISO/RTO market clearing |
| Load & renewable forecasting | Short-term and day-ahead |
| Settlement & reconciliation | Meter-to-market settlement |
| Hedging & risk analytics | Price risk, exposure, VaR |
| Renewable certificate tracking | RECs, guarantees of origin |

### 20.3 Oil, Gas & Chemicals

| Category | What It Is |
|---|---|
| Upstream reservoir simulation | Subsurface modeling |
| Drilling & completions software | Well planning, real-time ops |
| Production optimization | Artificial lift, allocation |
| Pipeline SCADA & leak detection | Integrity, monitoring |
| Integrity management | ILI, corrosion, risk |
| Refining & process optimization | Planning, blending, scheduling |
| Terminal & marine operations | Loading, bunkering, inventory |
| Process safety & HSE | PSM, HAZOP, incident |
| Emissions & methane monitoring | LDAR, flaring, reporting |

### 20.4 Nuclear

| Category | What It Is |
|---|---|
| Reactor operations support | Procedures, configuration, chemistry |
| Nuclear safety analysis | Codes, licensing, PSA |
| Radiation monitoring | Dosimetry, environmental, waste |
| Fuel cycle management | Fabrication, burnup, storage |
| Decommissioning software | Planning, characterization, waste |
| Regulatory compliance | NRC, IAEA, safeguards |

### 20.5 Renewables, DER & Storage

| Category | What It Is |
|---|---|
| Solar monitoring & O&M | Performance, soiling, faults |
| Wind farm management | SCADA, power curve, O&M |
| Hydro operations | Dispatch, environmental, safety |
| DERMS | Distributed energy resource management |
| VPP platforms | Aggregation, dispatch, market participation |
| Battery management & analytics | BMS data, degradation, safety |
| Microgrid controllers | Islanding, optimization, resilience |
| Interconnection management | Queue, studies, hosting capacity |

### 20.6 EV Charging & Mobility Energy

| Category | What It Is |
|---|---|
| Charging network management | OCPP, OCPI, roaming |
| Charge point operators | Billing, uptime, utilization |
| Fleet depot charging | Scheduling, load management |
| V2G / V2X software | Bidirectional dispatch |
| Home charging management | Scheduling, utility programs |
| EV routing & trip planning | Range, charging stops |

### 20.7 Climate, Carbon & Sustainability Data

| Category | What It Is |
|---|---|
| Carbon accounting | Scope 1/2/3, emissions factors |
| MRV platforms | Measurement, reporting, verification |
| Carbon markets & registries | Credits, issuance, retirement |
| CCUS monitoring | Storage, leakage, verification |
| Climate risk analytics | Physical and transition risk |
| Adaptation & resilience planning | Hazard, vulnerability, investment |
| Biodiversity & nature metrics | TNFD, habitat, restoration |
| Water stewardship | Withdrawal, discharge, risk |
| Waste & circularity | Tracking, diversion, compliance |
| ESG reporting & assurance | CSRD, ISSB, GRI, SASB |

### 20.8 Water, Wastewater & Environment

| Category | What It Is |
|---|---|
| Water network management | Leak, NRW, pressure, DMA |
| Hydraulic modeling | EPANET, InfoWorks, SWMM |
| Treatment plant SCADA | Process control, dosing, compliance |
| Water quality & sampling | LIMS, compliance, reporting |
| Stormwater & CSO management | Monitoring, green infrastructure |
| Asset condition & rehabilitation | CCTV, acoustic, prioritization |
| Air quality monitoring | Sensors, modeling, reporting |
| Environmental compliance | Permits, DMR, inspections |

---

## 21. Agriculture, Food & Ocean Software

### 21.1 Farm Management & Precision Agriculture

| Category | What It Is |
|---|---|
| Farm management (FMIS) | Fields, crops, operations, records |
| Field mapping & GIS | Boundaries, soil, zones |
| Variable rate prescriptions | Seeding, fertilizer, irrigation |
| Precision equipment control | Autosteer, section control, guidance |
| Yield monitoring & analytics | Harvest data, benchmarking |
| Remote sensing analytics | NDVI, multispectral, thermal |
| Weather & frost monitoring | Forecast, alerts, degree days |
| Irrigation management | Scheduling, moisture, efficiency |
| Crop scouting & pest management | Imagery, scouting, IPM |
| Carbon & sustainability (ag) | Soil carbon, MRV, credits |
| Farm finance & risk | Insurance, hedging, lending |

### 21.2 Livestock, Dairy & Aquaculture

| Category | What It Is |
|---|---|
| Herd management | ID, health, reproduction, genealogy |
| Precision livestock monitoring | Sensors, behavior, health alerts |
| Milking & dairy management | Parlor, robots, milk quality |
| Feed & nutrition management | Rations, inventory, formulation |
| Grazing & pasture management | Rotation, virtual fence |
| Aquaculture management | Stock, feed, water quality, harvest |
| Animal health surveillance | Disease, mortality, reporting |

### 21.3 Food Safety, Traceability & Supply

| Category | What It Is |
|---|---|
| Food safety & HACCP | Plans, monitoring, verification |
| Traceability & recall | Lot, batch, chain of custody |
| Cold chain monitoring | Temperature, excursions |
| Supplier verification | Audits, certifications, FSMA |
| Labeling & compliance | Allergens, nutrition, origin |
| Quality & lab management | Testing, specifications, COAs |
| Commodity trading & risk | Origination, hedging, logistics |

### 21.4 Food Tech & Alternative Protein

| Category | What It Is |
|---|---|
| Bioprocess software | Fermentation, scale-up, monitoring |
| Cellular agriculture tooling | Cell culture, media, bioreactors |
| Plant-based formulation | Recipe, texture, sensory |
| Novel food regulatory | GRAS, EFSA, labeling, dossiers |
| Techno-economic modeling | Cost, scale, LCA |
| Sensory & consumer testing | Panels, preferences, analytics |

### 21.5 Forestry, Land Use & Ocean

| Category | What It Is |
|---|---|
| Forestry management | Inventory, growth, harvest planning |
| Forest carbon MRV | Sequestration, verification, credits |
| Wildfire risk & fuel management | Modeling, treatment planning |
| Land use & conservation | Parcels, easements, compliance |
| Fisheries management | Stock assessment, quota, catch reporting |
| VMS & catch monitoring | Vessel monitoring, observers, e-logbooks |
| IUU fishing detection | AIS analytics, dark vessel, patrol |
| Aquaculture & marine operations | Farm management, environmental monitoring |
| Oceanographic data platforms | Buoys, sensors, models, forecasts |
| Marine protected areas | Monitoring, enforcement, reporting |

---

## 22. Construction, Real Estate & Facilities Software

### 22.1 Design, BIM & Engineering

| Category | What It Is |
|---|---|
| BIM authoring | Revit, ArchiCAD, Tekla, Bentley |
| Civil & infrastructure design | Civil 3D, InfraWorks, OpenRoads |
| Clash detection & coordination | Navisworks, Solibri, BIM coordination |
| Reality capture | Laser scanning, photogrammetry, drones |
| Scan-to-BIM | Point cloud processing, modeling |
| 4D/5D/6D BIM | Schedule, cost, sustainability integration |
| Digital twin (built environment) | Operations, asset, energy |
| Detailing & fabrication | Rebar, steel, MEP spooling |
| Generative design | Optimization of layouts and structures |

### 22.2 Project & Field Management

| Category | What It Is |
|---|---|
| Construction management platforms | Project controls, documents, RFIs |
| Field management | Daily reports, inspections, punch lists |
| Schedule management | CPM, P6, Last Planner |
| Document control | Drawings, submittals, transmittals |
| RFI & submittal management | Workflow and tracking |
| Quality management (construction) | ITPs, NCRs, inspections |
| Safety management | Orientations, incidents, toolbox talks |
| Workforce & time tracking | Crew, attendance, payroll |
| Equipment & fleet telematics | Utilization, maintenance, fuel |
| Progress & productivity analytics | Earned value, productivity rates |

### 22.3 Cost, Estimating & Procurement

| Category | What It Is |
|---|---|
| Estimating & takeoff | Quantity takeoff, pricing |
| Cost management | Budgets, commitments, change orders |
| Bidding & tendering | Bid solicitation, leveling, awards |
| Subcontractor management | Prequalification, compliance, payments |
| Lien & compliance management | Waivers, insurance, certified payroll |
| Progress billing | Pay applications, retainage |
| Procurement (construction) | Materials, long-lead, logistics |

### 22.4 Real Estate & Property

| Category | What It Is |
|---|---|
| Listing & MLS platforms | Listings, syndication, search |
| Transaction management | Offers, contracts, disclosures, closing |
| Title & escrow | Title search, closing, recording |
| Appraisal & valuation | Appraisals, AVMs, market analysis |
| Property management | Leasing, rent, maintenance, accounting |
| HOA & community association | Dues, violations, meetings |
| Commercial real estate | Leasing, underwriting, asset management |
| Investment & portfolio management | Acquisitions, valuations, reporting |
| REIT & fund accounting | NAV, distributions, compliance |
| Tenant & resident experience | Portals, requests, communication |

### 22.5 Facilities, Workplace & Infrastructure

| Category | What It Is |
|---|---|
| IWMS / CAFM | Space, leases, assets, maintenance |
| CMMS | Work orders, PM, parts |
| Lease administration | Abstracting, payments, critical dates |
| Space & occupancy analytics | Utilization, sensors, planning |
| Workplace experience | Booking, wayfinding, services |
| Building management (BMS) | HVAC, lighting, access, energy |
| Energy & sustainability (buildings) | Benchmarking, carbon, retrofits |
| Smart building IoT | Sensors, analytics, automation |
| Public works & infrastructure | Assets, work orders, inspections |
| Bridge & structural inspection | NBIS, condition, prioritization |
| Water & wastewater assets | Pipes, pumps, condition, CIP |
| Capital planning | Condition assessment, prioritization |

---

## 23. Transportation, Automotive & Mobility Software

### 23.1 Automotive & Software-Defined Vehicles

| Category | What It Is |
|---|---|
| AUTOSAR Classic / Adaptive | ECU software architecture |
| Vehicle OS & middleware | Hypervisor, communication, lifecycle |
| ADAS software | Perception, planning, driver monitoring |
| Autonomous driving stacks | L4/L5 perception, planning, control |
| Sensor fusion (automotive) | Camera, radar, LiDAR fusion |
| Cockpit & infotainment | IVI, HMI, Android Automotive |
| OTA updates | FOTA/SOTA, campaign management |
| Vehicle cybersecurity | ISO/SAE 21434, CSMS, SUMS |
| Functional safety | ISO 26262, ASIL, SOTIF |
| Diagnostics & service | DTC, remote diagnostics, repair |
| Connected car platforms | Telematics, data, services |
| V2X software | DSRC, C-V2X, safety applications |

### 23.2 Fleet, Telematics & Commercial Vehicles

| Category | What It Is |
|---|---|
| Fleet management | Utilization, maintenance, compliance |
| Telematics | GPS, driver behavior, fuel, video |
| ELD / HOS compliance | Hours of service, inspections |
| Driver monitoring & safety | DMS, coaching, risk scoring |
| Fuel & energy management | Consumption, routing, EV transition |
| Maintenance & uptime | Predictive maintenance, work orders |
| Insurance telematics | UBI, risk scoring |
| Fleet electrification planning | Depot, charging, TCO |

### 23.3 Transit, Rail & Public Mobility

| Category | What It Is |
|---|---|
| Transit operations | Scheduling, dispatch, AVL |
| Fare collection | AFC, contactless, mobile ticketing |
| Paratransit & demand response | Scheduling, eligibility, routing |
| Rail operations | Dispatch, signaling, PTC |
| Rail asset management | Track, rolling stock, inspections |
| Station & passenger experience | Information, accessibility, security |
| MaaS platforms | Multimodal trip planning, payments |
| Micromobility | Fleet, geofencing, rebalancing |

### 23.4 Urban Mobility, Traffic & ITS

| Category | What It Is |
|---|---|
| Traffic management | Signal control, adaptive timing |
| Freeway management | Ramp metering, incident detection |
| Work zone & safety | Planning, monitoring, alerts |
| Tolling & congestion pricing | Collection, back office, enforcement |
| Parking management | Guidance, payments, enforcement |
| Curbside management | Zones, reservations, loading |
| Connected vehicle infrastructure | RSUs, V2I applications |
| Multimodal analytics | Travel demand, mode share |

### 23.5 EV Charging & Energy-Mobility

| Category | What It Is |
|---|---|
| Charging network management | OCPP, uptime, pricing |
| Roaming & interoperability | OCPI, cross-network billing |
| Depot & fleet charging | Scheduling, load, optimization |
| V2G / V2X | Bidirectional dispatch, markets |
| Home charging | Scheduling, utility programs |
| Charging analytics | Utilization, reliability, siting |

---

## 24. Aviation, Maritime & Rail Software

### 24.1 Airline & Airport Operations

| Category | What It Is |
|---|---|
| Airline operations control | Dispatch, crew, irregular ops |
| Crew scheduling & rostering | Pairing, fatigue, compliance |
| Flight planning & fuel | Route, weather, W&B |
| Revenue management | Pricing, inventory, forecasting |
| Distribution & GDS | NDC, indirect channels |
| Loyalty & CRM | FFP, campaigns, personalization |
| Airport operations (AODB) | Resource, stand, gate management |
| Passenger processing (DCS) | Check-in, boarding, baggage |
| Baggage tracking | BRS, RFID, mishandled |
| Airport security & biometrics | Screening, identity, access |
| Turnaround & ground handling | GSE, scheduling, automation |

### 24.2 Aviation Maintenance & Airworthiness

| Category | What It Is |
|---|---|
| MRO software | Work orders, parts, compliance |
| CAMO / continuing airworthiness | Airworthiness management |
| Maintenance planning | MSG-3, task cards |
| Reliability programs | Component reliability, trends |
| AD/SB compliance | Directives, service bulletins |
| Engine & component health | Predictive maintenance |
| Records & traceability | Logbooks, traceability, tags |

### 24.3 Maritime, Ports & Shipping

| Category | What It Is |
|---|---|
| Vessel operations | Voyage, charter, performance |
| Voyage optimization | Routing, weather, fuel |
| Emissions & compliance | CII, EEXI, EU ETS, MRV |
| Port & terminal (TOS) | Yard, berth, crane, vessel |
| Vessel traffic management (VTS) | Traffic, safety, monitoring |
| AIS & maritime surveillance | Tracking, dark fleet, IUU |
| Port security (ISPS) | Access, screening, incidents |
| Fleet management (shipping) | Crew, maintenance, procurement |
| Chartering & shipbroking | Fixtures, rates, contracts |
| Maritime insurance & claims | P&I, H&M, salvage |

### 24.4 Rail

| Category | What It Is |
|---|---|
| Rail dispatch & signaling | Movement authority, interlocking |
| Positive train control | Safety enforcement systems |
| Rolling stock management | Fleet, maintenance, reliability |
| Track & infrastructure management | Inspections, geometry, assets |
| Rail freight & intermodal | Yard, consignment, tracking |
| Rail safety & compliance | Regulatory, incident, audits |

### 24.5 UTM, eVTOL & Advanced Air Mobility

| Category | What It Is |
|---|---|
| UAS traffic management | Airspace authorization, deconfliction |
| Drone operations management | Missions, compliance, fleet |
| Vertiport management | Scheduling, ground ops, charging |
| eVTOL operations | Fleet, dispatch, maintenance |
| Airspace integration | DAA, flight rules, corridors |

---

## 25. Telecom, Networking & Communications Software

### 25.1 OSS / BSS

| Category | What It Is |
|---|---|
| BSS suites | Billing, CRM, catalog, order |
| Charging & mediation | Real-time charging, rating |
| OSS assurance | Fault, performance, service quality |
| Service fulfillment | Order orchestration, provisioning |
| Network inventory | Physical/logical resource inventory |
| Revenue assurance | Leakage detection, reconciliation |
| Interconnect & settlement | Roaming, wholesale settlement |
| Number management | Portability, numbering databases |

### 25.2 Network, RAN & 5G/6G

| Category | What It Is |
|---|---|
| 5G core software | AMF, SMF, UPF, policy |
| RAN software & O-RAN | RIC, xApps, rApps, SMO |
| Network slicing | Slice design, SLA, assurance |
| Private 5G platforms | Deployment, management, integration |
| SDN & NFV orchestration | MANO, VNF/CNF lifecycle |
| Network automation | Closed-loop, intent-based |
| Spectrum management | SAS, CBRS, coordination |
| Network digital twin | Planning, simulation, optimization |

### 25.3 Satellite, NTN & Broadcast

| Category | What It Is |
|---|---|
| SATCOM resource management | Beam, capacity, allocation |
| Modem & gateway control | Waveform, virtualization |
| NTN integration | Direct-to-device, roaming |
| Broadcast playout & automation | Channel playout, scheduling |
| DTH & satellite TV | Conditional access, middleware |
| Content distribution | Contribution, distribution, encoding |

### 25.4 UCaaS, CPaaS & Messaging

| Category | What It Is |
|---|---|
| UCaaS | Voice, video, chat, meetings |
| CPaaS | SMS, voice, video APIs, identity |
| Contact center (CCaaS) | Routing, agent assist, WFM |
| Messaging platforms | SMS, RCS, A2P, WhatsApp |
| Voice infrastructure | VoIP, SIP, WebRTC |
| Emergency services | E911, NG911, location |
| Lawful intercept & compliance | CALEA, STIR/SHAKEN, traceback |

### 25.5 Internet Infrastructure

| Category | What It Is |
|---|---|
| DNS & registry software | Authoritative, recursive, DNSSEC |
| CDN control planes | Cache, routing, purging |
| Peering & IXP software | Route servers, looking glass |
| DDoS & scrubbing | Attack mitigation |
| Internet measurement | BGP, outage, performance |

---

## 26. Media, Entertainment & Gaming Software

### 26.1 Production, Post & VFX

| Category | What It Is |
|---|---|
| Production management | Budgeting, scheduling, crew |
| Asset management (MAM) | Ingest, catalog, retrieval |
| Editing & post workflows | NLE, color, audio, review |
| VFX pipelines | Rendering, simulation, compositing |
| Animation & 3D | Modeling, rigging, animation |
| Virtual production | LED volumes, real-time engines |
| Motion capture | Tracking, retargeting |
| Render farm management | Job scheduling, cloud rendering |

### 26.2 Broadcast, Streaming & OTT

| Category | What It Is |
|---|---|
| Playout & automation | Channel playout, scheduling |
| Encoding & packaging | Transcoding, packaging, DRM |
| Streaming platforms | VOD, live, FAST, SVOD |
| CDN & QoE | Delivery, monitoring, analytics |
| Recommendation & personalization | Content discovery |
| Metadata & EPG | Catalog, rights, schedules |
| Ad insertion | SSAI, dynamic ad insertion |
| Broadcast newsroom (NRCS) | Rundowns, scripts, graphics |

### 26.3 Rights, Royalties & Publishing

| Category | What It Is |
|---|---|
| Rights management | Licensing, clearances, territories |
| Royalty accounting | Statements, payments, audits |
| Music publishing | Catalog, splits, PRO reporting |
| Distribution & DSP delivery | Metadata, delivery, royalties |
| Content protection | DRM, watermarking, anti-piracy |
| Archives & preservation | Digitization, storage, access |

### 26.4 Gaming & Interactive

| Category | What It Is |
|---|---|
| Game engines | Unreal, Unity, proprietary |
| Live ops & backend | Matchmaking, economy, seasons |
| Game analytics | Telemetry, retention, monetization |
| Anti-cheat & moderation | Fair play, trust and safety |
| Cloud gaming | Streaming, latency, input |
| Esports platforms | Tournaments, brackets, broadcast |
| UGC & creator tools | Modding, marketplaces |
| XR & metaverse platforms | Avatars, spatial, social |

### 26.5 Music, Audio & Podcasts

| Category | What It Is |
|---|---|
| DAW & audio production | Recording, mixing, mastering |
| Music distribution | DSP delivery, royalties |
| Podcast hosting & analytics | RSS, measurement, ads |
| Audio advertising | Dynamic insertion, measurement |
| Radio automation | Playout, scheduling, traffic |

### 26.6 News, Publishing & Creator Economy

| Category | What It Is |
|---|---|
| CMS (news/publishing) | Editorial, workflow, paywalls |
| Subscription & membership | Metering, billing, retention |
| Newsletters & email publishing | Authoring, delivery, analytics |
| Creator platforms | Monetization, memberships, tips |
| Content moderation | Policy enforcement, CSAM, copyright |
| Rights & syndication | Licensing, feeds, republication |

### 26.7 Advertising & AdTech

| Category | What It Is |
|---|---|
| DSP / SSP / exchanges | Programmatic buying and selling |
| Ad servers | Campaign delivery, pacing |
| DMP & CDP (adtech) | Audience segmentation |
| Identity & clean rooms | Privacy-safe targeting |
| Measurement & attribution | MMM, incrementality, viewability |
| Brand safety & fraud | Verification, IVT detection |
| Retail media | On-site, off-site, measurement |
| CTV / OTT advertising | Streaming ad delivery |
| DOOH | Digital out-of-home |
| Creative & production | DCO, asset workflow, review |

---

## 27. Retail, eCommerce & CPG Software

### 27.1 eCommerce Platforms & Storefront

| Category | What It Is |
|---|---|
| eCommerce platforms | Storefront, catalog, checkout |
| Headless / composable commerce | API-first, MACH architecture |
| Marketplace software | Multi-vendor, commissions, payouts |
| Cart & checkout | Payments, tax, shipping, fraud |
| Search & navigation | Site search, merchandising |
| Personalization & recommendations | Product discovery |
| Subscription commerce | Recurring billing, boxes |
| B2B commerce | Punchout, pricing, accounts |

### 27.2 Merchandising, PIM & Content

| Category | What It Is |
|---|---|
| PIM | Product data, attributes, variants |
| DAM | Digital asset management |
| Content syndication | Retailer and marketplace feeds |
| Merchandising & assortment | Category planning, planograms |
| Pricing & markdown optimization | Elasticity, competitive pricing |
| Promotions & loyalty | Offers, points, tiers |
| Reviews & UGC | Ratings, moderation, syndication |

### 27.3 Store Operations & POS

| Category | What It Is |
|---|---|
| POS systems | Checkout, payments, returns |
| Store management | Tasks, audits, communication |
| Workforce management (retail) | Scheduling, labor, productivity |
| Inventory accuracy | Cycle counts, RFID, computer vision |
| Self-checkout & kiosks | Automated checkout |
| Cashierless / scan-and-go | Frictionless store tech |
| Loss prevention | Shrink analytics, EAS, video |

### 27.4 Fulfillment, Returns & Last Mile

| Category | What It Is |
|---|---|
| Order management (OMS) | Sourcing, routing, promises |
| Warehouse & fulfillment (retail) | WMS, robotics, packing |
| Ship-from-store / BOPIS | Distributed fulfillment |
| Returns & reverse logistics | RMA, disposition, resale |
| Delivery & last mile | Routing, tracking, proof |
| Dropship & vendor fulfillment | Supplier integration |

### 27.5 Payments, Fraud & Tax (Retail)

| Category | What It Is |
|---|---|
| Payment acceptance | Cards, wallets, BNPL |
| Fraud prevention | Scoring, chargebacks |
| Tax & compliance | Sales tax, VAT, exemption |
| Cross-border & duties | Landed cost, compliance |

### 27.6 Grocery, Fashion, Beauty & CPG

| Category | What It Is |
|---|---|
| Grocery & fresh | Perishables, replenishment, e-grocery |
| Convenience & fuel retail | Forecourt, convenience, loyalty |
| Fashion & apparel | PLM, size, fit, returns |
| Beauty & personal care | Assortment, sampling, loyalty |
| CPG & consumer goods | Trade promotion, retail execution |
| Field sales & merchandising | Store audits, compliance |
| Trade promotion management | Spend, claims, optimization |
| Demand sensing (CPG) | Short-term forecasting |

---

## 28. Marketing, Sales & Customer Software

### 28.1 Marketing

| Category | What It Is |
|---|---|
| Marketing automation | Campaigns, journeys, scoring |
| Email & SMS marketing | Campaigns, deliverability |
| Push & in-app messaging | Mobile engagement |
| Content marketing & SEO | Content ops, optimization |
| Social media management | Publishing, listening, analytics |
| Influencer & creator platforms | Campaigns, measurement |
| ABM & demand gen | Account targeting, intent |
| Events & webinar platforms | Registration, engagement |
| Marketing analytics & attribution | Multi-touch, MMM |
| Brand & creative operations | MRM, review, approvals |

### 28.2 Sales & Revenue Operations

| Category | What It Is |
|---|---|
| CRM | Accounts, contacts, pipeline |
| Sales engagement | Sequences, cadences, dialer |
| Revenue intelligence | Conversation analytics, forecasting |
| CPQ | Configure, price, quote |
| CLM (sales) | Contract generation, approvals |
| E-signature | Execution and audit |
| Sales enablement | Content, training, coaching |
| Territory & quota planning | Coverage, compensation |
| Revenue operations | Data hygiene, forecasting, analytics |
| Channel & partner management | PRM, deal registration |

### 28.3 Customer Support & Experience

| Category | What It Is |
|---|---|
| Help desk / ticketing | Cases, SLAs, routing |
| Omnichannel contact center | Voice, chat, email, social |
| Conversational AI & chatbots | Virtual agents, deflection |
| Knowledge management | Articles, self-service |
| Field service | Dispatch, work orders, mobile |
| Customer success | Health scoring, renewals |
| Voice of customer | Surveys, NPS, CSAT, sentiment |
| Quality assurance & coaching | Call scoring, compliance |
| Workforce management (CX) | Forecasting, scheduling |

### 28.4 Loyalty, Community & Engagement

| Category | What It Is |
|---|---|
| Loyalty platforms | Points, tiers, rewards |
| Referral & affiliate | Tracking, payouts |
| Community platforms | Forums, groups, moderation |
| Gamification | Challenges, badges, engagement |
| Feedback & ideation | Product feedback, voting |

### 28.5 Product, UX & Analytics

| Category | What It Is |
|---|---|
| Product analytics | Funnels, retention, cohorts |
| Experimentation & A/B testing | Feature flags, stats engine |
| Session replay & heatmaps | Behavioral analytics |
| UX research platforms | Interviews, usability testing |
| Design & prototyping | Figma-class collaboration |
| Customer data platform (CDP) | Identity resolution, activation |
| Survey & research | Panels, questionnaires, analysis |

---

## 29. HR, Workforce & Talent Software

### 29.1 Core HR & Payroll

| Category | What It Is |
|---|---|
| HRIS / HCM | Employee records, org, workflows |
| Payroll | Multi-state, global, tax, garnishment |
| Benefits administration | Enrollment, carriers, COBRA |
| Time & attendance | Clocks, timesheets, PTO |
| Leave management | FMLA, disability, absence |
| Compliance | I-9, EEO, ACA, reporting |
| Global employment (EOR/PEO) | Employer of record, compliance |

### 29.2 Recruiting & Onboarding

| Category | What It Is |
|---|---|
| ATS | Requisitions, candidates, pipeline |
| Sourcing & CRM | Talent pools, outreach |
| Job boards & programmatic | Distribution, spend |
| Interview & assessment | Structured interviews, testing |
| Background checks | Screening, drug testing |
| Offer & onboarding | Preboarding, provisioning |
| Candidate experience | Communication, scheduling |

### 29.3 Learning, Skills & Development

| Category | What It Is |
|---|---|
| LMS / LXP | Courses, paths, compliance |
| Skills & competency | Taxonomy, assessment, gaps |
| Career & mobility | Paths, internal marketplace |
| Coaching & mentoring | Programs, matching, feedback |
| Certifications & credentials | Tracking, renewal, verification |

### 29.4 Performance, Engagement & Compensation

| Category | What It Is |
|---|---|
| Performance management | Reviews, goals, OKRs, feedback |
| Continuous feedback | Check-ins, recognition |
| Engagement surveys | Pulse, eNPS, action planning |
| Compensation management | Benchmarking, structures, equity |
| Total rewards | Statements, benefits, perks |
| Recognition & rewards | Peer recognition, incentives |

### 29.5 Workforce Management & Contingent Labor

| Category | What It Is |
|---|---|
| WFM | Forecasting, scheduling, adherence |
| Labor scheduling | Shift optimization, compliance |
| Contingent workforce (VMS) | Contractors, SOW, spend |
| Gig & staffing platforms | Matching, payments, compliance |
| Workforce planning | Headcount, skills, scenarios |
| Labor analytics | Productivity, cost, attrition |

### 29.6 Employee Experience, Analytics & Compliance

| Category | What It Is |
|---|---|
| Intranet & employee experience | Communications, services |
| People analytics | Attrition, DEI, org network |
| DEI & inclusion | Representation, pay equity, reporting |
| Ethics & investigations | Case management, hotline |
| Employee relations | Cases, policies, documentation |
| HR compliance & audits | Records, reporting, audits |

---

## 30. Collaboration, Productivity & Work Management

### 30.1 Office, Email & Calendar

| Category | What It Is |
|---|---|
| Office suites | Documents, spreadsheets, slides |
| Email platforms | Business email, security, compliance |
| Calendar & scheduling | Meeting scheduling, room booking |
| Video conferencing | Meetings, webinars, rooms |
| Team chat | Channels, DMs, integrations |
| Unified workspace | Docs, chat, meetings combined |

### 30.2 Project & Work Management

| Category | What It Is |
|---|---|
| Project management | Tasks, timelines, dependencies |
| Work management | Cross-team work, requests |
| Agile & sprint tools | Backlogs, boards, velocity |
| Portfolio management | Prioritization, investment |
| Resource management | Capacity, allocation |
| Goals & OKRs | Alignment, tracking |
| Time tracking | Billable, utilization |
| Proofing & review | Creative review, approvals |

### 30.3 Knowledge, Documents & Search

| Category | What It Is |
|---|---|
| Wiki & knowledge base | Internal documentation |
| Enterprise search | Cross-app search, connectors |
| Document management (DMS) | Versioning, retention, security |
| Content management (ECM) | Enterprise content lifecycle |
| Capture & IDP | OCR, extraction, classification |
| E-signature | Execution, audit trail |
| Records management | Retention, disposition, compliance |
| Meeting transcription & notes | Recording, summaries, action items |

### 30.4 Design, Creative & Communications

| Category | What It Is |
|---|---|
| Design collaboration | Prototyping, libraries, handoff |
| Creative asset management | Brand assets, DAM |
| Internal communications | Employee comms, newsletters |
| Public relations | Media relations, monitoring, distribution |
| Crisis communications | Playbooks, alerts, response |
| Translation & localization | Content translation, management |

---

## 31. Low-Code, Automation & Integration

### 31.1 Low-Code / No-Code

| Category | What It Is |
|---|---|
| App builders | Drag-and-drop business apps |
| Workflow builders | Visual process automation |
| Form builders | Data capture, approvals |
| Citizen developer governance | Guardrails, environments, reviews |
| Internal tools platforms | Admin panels, CRUD apps |

### 31.2 RPA & Intelligent Automation

| Category | What It Is |
|---|---|
| RPA platforms | Bot orchestration, desktop automation |
| Document automation | IDP, extraction, classification |
| Decision automation | Rules engines, decision models |
| Process mining | Discovery, conformance, bottlenecks |
| Task mining | User interaction analysis |
| Orchestration & bots | Scheduling, exception handling |

### 31.3 BPM & Workflow

| Category | What It Is |
|---|---|
| BPM suites | Process modeling, execution, monitoring |
| Case management | Unstructured workflows |
| Process modeling | BPMN, DMN |
| Workflow engines | Durable execution, retries |
| Approval workflows | Multi-step approvals |

### 31.4 Integration & Messaging

| Category | What It Is |
|---|---|
| iPaaS | Cloud integration, connectors |
| ESB / API middleware | Legacy integration |
| Event-driven architecture | Event mesh, brokers |
| Webhooks & eventing | SaaS event delivery |
| EDI & B2B | Supply chain messaging |
| File transfer (MFT) | Managed file movement |

---

## 32. Semiconductor, Electronics & Hardware Engineering

### 32.1 EDA & Chip Design

| Category | What It Is |
|---|---|
| RTL simulation & verification | Functional verification |
| Formal verification (chip) | Equivalence, property checking |
| Synthesis | Logic synthesis to gates |
| Place & route | Physical design |
| Timing analysis | STA, closure |
| DRC / LVS | Physical verification |
| Signoff & tapeout | Final checks and release |
| Analog & mixed-signal | SPICE, RF design |
| IP cores & libraries | Arm, RISC-V, standard cells |
| Packaging design | Advanced packaging, chiplets |

### 32.2 PCB, Electronics & Hardware Design

| Category | What It Is |
|---|---|
| PCB design (ECAD) | Schematic, layout, libraries |
| SI/PI analysis | Signal and power integrity |
| Thermal analysis (electronics) | Enclosure and board thermal |
| EMC pre-compliance | Emissions and immunity testing |
| MCAD/CAE | Mechanical design and simulation |
| PLM (electronics) | BOM, change, compliance |
| DFM/DFT | Design for manufacturing and test |

### 32.3 Semiconductor Supply Chain & Compliance

| Category | What It Is |
|---|---|
| Fab MES & yield | Wafer tracking, yield analytics |
| Test & ATE data | Test program, data analysis |
| Material & equipment supply chain | Gases, chemicals, tools |
| Export controls & ECCN | Classification, licensing |
| Conflict minerals & traceability | 3TG, smelter verification |
| Counterfeit detection | Authentication, inspection |
| Obsolescence management | PCN, EOL, DMSMS |

### 32.4 Reliability, Qualification & Certification

| Category | What It Is |
|---|---|
| Reliability testing | HTOL, HAST, temp cycling |
| Qualification management | AEC-Q100, JESD, IEC |
| Functional safety (silicon) | ISO 26262, ASIL, safety manuals |
| Security certification | PSA, SESIP, Common Criteria |
| EMC & safety certification | FCC, CE, UL, UKCA |

---

## 33. Scientific, Lab & R&D Software

### 33.1 Lab Operations

| Category | What It Is |
|---|---|
| ELN | Electronic lab notebooks |
| LIMS | Sample, test, results management |
| Lab automation | Liquid handling, scheduling |
| Instrument integration | Device drivers, data capture |
| Inventory & sample management | Biobanking, consumables |
| Calibration & metrology | Traceability, calibration records |
| Lab safety & compliance | Chemical inventory, SDS, training |

### 33.2 Scientific Data & Analysis

| Category | What It Is |
|---|---|
| Cheminformatics | Compound registration, SAR, QSAR |
| Bioinformatics | NGS, variant, pathway analysis |
| Proteomics & metabolomics | Mass spec analysis |
| Imaging & microscopy | Image analysis, quantification |
| Spectroscopy software | NMR, MS, IR, UV analysis |
| Statistical analysis | R, Python, SAS, SPSS |
| High-performance computing | Cluster, job scheduling |
| Scientific data management | FAIR data, repositories |

### 33.3 Research Administration & Open Science

| Category | What It Is |
|---|---|
| Grants management | Proposals, awards, reporting |
| IRB & ethics | Protocol submission, review |
| Effort reporting | Time and certification |
| Research collaboration | Data sharing, teams |
| Preprint & repository platforms | Open access, archiving |
| Bibliometrics & research analytics | Impact, collaboration |

---

## 34. Quantum, Photonics & Emerging Tech

### 34.1 Quantum Computing Software

| Category | What It Is |
|---|---|
| Quantum SDKs | Circuit construction, compilation |
| Quantum compilers & optimizers | Transpilation, routing |
| Quantum simulators | Statevector, tensor network |
| Error mitigation & correction | NISQ mitigation, QEC |
| Hybrid quantum-classical | Variational algorithms |
| Quantum cloud access | Managed backends, job queues |
| Quantum-safe cryptography | PQC algorithms, migration tooling |

### 34.2 Quantum Sensing & Networking

| Category | What It Is |
|---|---|
| Quantum sensing control | Magnetometry, gravimetry, clocks |
| Quantum key distribution | QKD networks, key management |
| Quantum networking | Entanglement distribution, repeaters |
| Precision timing | Optical clocks, distribution |

### 34.3 Photonics, Optics & Materials

| Category | What It Is |
|---|---|
| Optical design | Lens, system, ray tracing |
| Photonics simulation | Waveguides, PICs, lasers |
| LiDAR design & simulation | Beam, scanning, point cloud |
| Materials informatics | Discovery, property prediction |
| Nanotech modeling | Atomistic, molecular dynamics |
| Metamaterials & metasurfaces | Design and optimization |

### 34.4 Neuromorphic & Unconventional Computing

| Category | What It Is |
|---|---|
| Neuromorphic SDKs | Spiking neural network tooling |
| Spiking simulation | SNN frameworks, hardware mapping |
| Analog & in-memory computing | Compiler and mapping tools |
| Photonic computing | Optical neural network tooling |
| DNA & molecular computing | Design and simulation |

### 34.5 Synthetic Biology & Biomanufacturing

| Category | What It Is |
|---|---|
| Genetic design software | CAD for DNA, parts libraries |
| Strain engineering | Metabolic modeling, design-build-test |
| Bioprocess control | Fermentation monitoring, scale-up |
| Biomanufacturing MES | Batch, quality, compliance |
| Biosafety & biosecurity | Screening, compliance, governance |

---

## 35. Nonprofit, Philanthropy & Civic Software

### 35.1 Nonprofit Operations

| Category | What It Is |
|---|---|
| Nonprofit CRM | Donors, constituents, engagement |
| Fundraising platforms | Campaigns, peer-to-peer, events |
| Grant management (grantseekers) | Applications, reporting, compliance |
| Grant management (grantmakers) | Intake, review, awards, impact |
| Donor advised funds | Administration, grants, reporting |
| Planned giving | Bequests, trusts, illustrations |
| Volunteer management | Recruitment, scheduling, tracking |
| Membership management | Dues, renewals, benefits |
| Program management | Outcomes, beneficiaries, reporting |
| Impact measurement | Theories of change, indicators, evaluation |

### 35.2 Philanthropy, Foundations & Associations

| Category | What It Is |
|---|---|
| Foundation management | Grants, investments, governance |
| Endowment & investment accounting | Pooled funds, spending rules |
| Association management (AMS) | Members, events, certification |
| Credentialing & certification bodies | Exams, renewals, standards |
| Standards development | Working groups, ballots, publication |

### 35.3 Advocacy, Organizing & Labor

| Category | What It Is |
|---|---|
| Advocacy & grassroots | Campaigns, petitions, actions |
| Organizing & canvassing | Lists, turf, conversations |
| Lobbying compliance | Registrations, disclosures |
| Union management | Membership, dues, grievances |
| Collective bargaining support | Proposals, costing, comparison |
| Worker organizing | Outreach, elections, committees |

### 35.4 Humanitarian & Development

| Category | What It Is |
|---|---|
| Humanitarian coordination | Clusters, needs assessments, 4W/5W |
| Beneficiary management | Registration, entitlements, deduplication |
| Cash & voucher assistance | Transfers, reconciliation, compliance |
| Supply chain & logistics (humanitarian) | Procurement, warehousing, fleet |
| Monitoring & evaluation | Indicators, surveys, learning |
| Protection & safeguarding | Case management, incident reporting |
| Development finance & impact | Portfolio, measurement, reporting |

---

## 36. Consumer, Personal & Lifestyle Software

### 36.1 Personal Finance & Money

| Category | What It Is |
|---|---|
| Budgeting apps | Spending, categories, goals |
| Investment & brokerage apps | Trading, portfolios, research |
| Robo-advisors (consumer) | Automated investing |
| Credit monitoring | Scores, reports, alerts |
| Debt management | Consolidation, payoff planning |
| Tax preparation (consumer) | Filing, refunds, audit defense |
| Bill management & subscriptions | Tracking, cancellation |
| Savings & round-ups | Automated saving |

### 36.2 Health, Fitness & Wellness

| Category | What It Is |
|---|---|
| Fitness apps | Workouts, tracking, coaching |
| Wearables & biosensors | Activity, heart rate, sleep |
| Nutrition & diet | Logging, macros, meal planning |
| Sleep tracking | Stages, coaching, devices |
| Mental wellbeing | Meditation, therapy, journaling |
| Habit & productivity | Routines, focus, streaks |
| Women's health | Cycle, fertility, pregnancy |
| Men's health & sexual health | Tracking, telehealth |
| Addiction & recovery | Support, tracking, coaching |

### 36.3 Family, Relationships & Social

| Category | What It Is |
|---|---|
| Dating apps | Matching, messaging, safety |
| Relationship & couples apps | Communication, counseling |
| Parenting & family | Milestones, schedules, shared care |
| Child safety & parental controls | Location, content, screen time |
| Caregiving coordination | Schedules, medication, communication |
| Eldercare & aging in place | Monitoring, alerts, check-ins |
| Social networks | Feeds, groups, messaging |
| Community & interest platforms | Forums, events, groups |
| Messaging & calling | Consumer messaging apps |

### 36.4 Home, Pets & Daily Life

| Category | What It Is |
|---|---|
| Smart home | Devices, automation, energy |
| Home security | Cameras, sensors, monitoring |
| Home maintenance & DIY | Guides, reminders, contractors |
| Home services marketplaces | Booking, payments, reviews |
| Cleaning & chores | Scheduling, tracking, gamification |
| Pet care | Health records, training, sitting |
| Veterinary practice software | Records, scheduling, billing |
| Automotive consumer apps | Maintenance, insurance, fuel |
| Personal safety | Alerts, check-ins, SOS |
| Identity & reputation (consumer) | Digital identity, breach monitoring |
| Legal consumer services | Documents, wills, disputes |
| Death & legacy planning | Wills, estates, digital legacy |

### 36.5 Travel, Local & Recreation

| Category | What It Is |
|---|---|
| Trip planning & booking | Flights, hotels, activities |
| Itinerary management | Reservations, documents, alerts |
| Local discovery | Restaurants, events, attractions |
| Outdoor & recreation | Maps, trails, safety, permits |
| Hobbies & crafts | Patterns, tutorials, communities |
| Gaming consumer platforms | Storefronts, social, streaming |
| Reading & audiobooks | Libraries, subscriptions, tracking |
| Language learning (consumer) | Courses, practice, conversation |

---

## 37. Cross-Cutting Platforms & Business Categories

### 37.1 Marketplace & Platform Software

| Category | What It Is |
|---|---|
| Marketplace platforms | Multi-sided, listings, payouts |
| Payments & escrow (marketplace) | Split payments, trust |
| Trust & safety (marketplace) | Fraud, abuse, disputes |
| Reputation & reviews | Ratings, verification, moderation |
| Supply & demand matching | Dispatch, pricing, allocation |
| Platform monetization | Commissions, subscriptions, ads |

### 37.2 Monetization, Billing & Pricing

| Category | What It Is |
|---|---|
| Subscription management | Plans, entitlements, lifecycle |
| Usage-based billing | Metering, rating, invoicing |
| Pricing & packaging | Experimentation, optimization |
| Entitlement management | Feature gating, licenses |
| Revenue recognition (SaaS) | ASC 606 automation |
| Dunning & recovery | Failed payment recovery |
| Tax & compliance (SaaS) | Global tax, e-invoicing |

### 37.3 Identity Resolution & Customer Data

| Category | What It Is |
|---|---|
| CDP | Unified customer profiles, activation |
| Identity resolution | Cross-device, cross-system matching |
| Data clean rooms | Privacy-safe collaboration |
| Consent & preference (cross-app) | Purpose-based data use |
| Customer 360 | Operational customer views |

### 37.4 Geospatial, Mapping & Earth Observation

| Category | What It Is |
|---|---|
| GIS platforms | Spatial data management, analysis |
| Mapping & routing APIs | Geocoding, directions, traffic |
| Geofencing & location services | Proximity, triggers, compliance |
| Earth observation platforms | Satellite imagery analytics |
| LiDAR & point cloud processing | Classification, extraction |
| Indoor mapping & positioning | Venue maps, wayfinding |
| Surveying & geodesy | Control, measurement, adjustment |
| Weather & climate data | Forecasts, historical, risk |

### 37.5 Language, Voice & Accessibility

| Category | What It Is |
|---|---|
| Machine translation | Text and speech translation |
| Localization management | Strings, workflows, QA |
| Speech-to-text | Transcription, diarization |
| Text-to-speech | Synthetic voice, custom voices |
| Voice assistants & NLU | Intent, dialogue, ASR |
| Accessibility platforms | Audits, remediation, overlays |
| Assistive technology | Screen readers, captions, alt formats |

### 37.6 Fraud, Risk & Trust and Safety

| Category | What It Is |
|---|---|
| Fraud detection (cross-industry) | Scoring, rules, device intelligence |
| Identity fraud | Synthetic identity, account takeover |
| AML / sanctions (cross-industry) | Screening, monitoring |
| Chargeback & dispute management | Evidence, representment |
| Trust & safety platforms | Policy, moderation, escalation |
| Content moderation | Text, image, video, CSAM |
| Abuse detection | Spam, harassment, manipulation |
| Risk scoring & decisioning | Real-time decisions |

### 37.7 Document AI & Intelligent Document Processing

| Category | What It Is |
|---|---|
| OCR & extraction | Text, tables, forms, handwriting |
| Document classification | Routing, tagging |
| Intelligent document processing | End-to-end document workflows |
| Contract analytics | Clause extraction, obligations |
| Invoice & AP automation | Capture, matching, approval |
| Claims document processing | Intake, triage, adjudication |

### 37.8 Computer Vision & Media AI Platforms

| Category | What It Is |
|---|---|
| Vision model platforms | Training, deployment, monitoring |
| Video analytics | Detection, tracking, events |
| Image generation & editing | Generative media tooling |
| Deepfake & synthetic media detection | Authenticity verification |
| Visual search | Similarity, recognition |
| Document & scene understanding | Layout, structure, semantics |

### 37.9 Experimentation, Feature Management & Personalization

| Category | What It Is |
|---|---|
| Feature flag platforms | Toggles, targeting, rollout |
| Experimentation platforms | A/B, multivariate, stats |
| Personalization engines | Real-time content and offers |
| Recommendation systems | Collaborative, content-based |
| Search relevance platforms | Ranking, tuning, evaluation |

### 37.10 Developer Marketplaces & Ecosystem

| Category | What It Is |
|---|---|
| API marketplaces | Discovery, keys, usage, billing |
| App marketplaces | Listings, install, billing |
| SDK distribution | Package, version, docs |
| Sandbox & test environments | Safe integration testing |
| Partner & reseller portals | Deal registration, enablement |
| Integration directories | Connector catalogs, certifications |

---

## 38. Operating Systems, Firmware & Platform Software (Cross-Domain)

| Category | What It Is |
|---|---|
| Desktop OS | Windows, macOS, Linux distributions |
| Server OS | Enterprise Linux, Windows Server |
| Mobile OS | Android, iOS, embedded Android |
| Embedded Linux | Yocto, Buildroot, custom BSPs |
| RTOS | FreeRTOS, Zephyr, QNX, VxWorks, ThreadX |
| Safety-certified OS | DO-178C, IEC 61508, ARINC 653 |
| Hypervisors | Type 1/2, microVMs, mixed-criticality |
| Boot firmware | UEFI, U-Boot, coreboot, secure boot |
| Device drivers & BSPs | Board support, peripherals |
| Firmware update systems | OTA, A/B, rollback, delta |
| Device management | Provisioning, config, telemetry |
| Separation kernels | Partitioned multi-criticality systems |
| Unikernels & library OS | Specialized single-purpose kernels |
| Real-time Linux | PREEMPT_RT, Xenomai |
| Virtualization management | KVM, Xen, hypervisor orchestration |

---

## 39. Industry-Specific Compliance & Certification Software

| Category | What It Is |
|---|---|
| Aviation certification | DO-178C, DO-254, ARP4754A, ARP4761 |
| Automotive safety | ISO 26262, SOTIF, ASPICE |
| Medical device compliance | IEC 62304, ISO 13485, FDA/CE |
| Industrial safety | IEC 61508, ISO 13849, SIL/PL |
| Nuclear safety | 10 CFR 50, IAEA, PSA tooling |
| Rail safety | EN 50126/50128/50129, SIL |
| Marine compliance | IMO, class society, ISM |
| Building codes | IBC, NFPA, ADA, local codes |
| Environmental permits | EPA, state, NPDES, air permits |
| Food safety | HACCP, FSMA, GFSI |
| Pharmaceutical GxP | GMP, 21 CFR Part 11, Annex 11 |
| Defense certification | RMF, ATO, CMMC, STANAG |
| Export control | ITAR, EAR, ECCN, licenses |
| Privacy certification | GDPR, CCPA, ISO 27701 |
| Financial compliance | Basel, MiFID, EMIR, Dodd-Frank |
| Energy compliance | NERC CIP, FERC, state PUC |
| Telecom compliance | FCC, CE, type approval, lawful intercept |
| Accessibility compliance | WCAG, Section 508, ADA, EN 301 549 |

---

## 40. Business Model & Monetization Categories

| Category | What It Is |
|---|---|
| Seat-based SaaS | Per-user subscription |
| Usage-based pricing | Consumption, metered billing |
| Outcome-based pricing | Paid on results |
| Freemium | Free tier with paid upgrade |
| Open-core | Free foundation, paid advanced |
| Platform fees | Take rate on transactions |
| Marketplace commissions | Multi-sided take rates |
| Hardware-enabled software | Device-attached subscriptions |
| License + maintenance | Perpetual license with support |
| Managed service (MSP/MSSP) | Outsourced operations |
| Professional services | Implementation, integration |
| Training & certification | Courses, exams, credentials |
| Data & analytics products | Feeds, benchmarks, reports |
| API monetization | Per-call, tiers, rate limits |
| Advertising & sponsorship | Ad-supported software |
| Financing & embedded fintech | Lending, payments, BNPL |
| Insurance & warranty | Attached protection products |
| RaaS | Robot-as-a-service bundles |
| DaaS | Device-as-a-service bundles |
| XaaS bundles | Combined hardware/software/services |

---

## 41. Cross-Industry Functional Categories (Not Yet Captured Above)

| Category | What It Is |
|---|---|
| Enterprise resource planning (ERP) | Finance, supply chain, HR, manufacturing |
| Customer relationship management (CRM) | Sales, service, marketing |
| Human capital management (HCM) | HR, payroll, talent |
| IT service management (ITSM) | Incidents, requests, assets |
| Enterprise asset management (EAM) | Asset lifecycle, maintenance |
| Enterprise content management (ECM) | Documents, records, workflows |
| Business intelligence (BI) | Dashboards, reporting, analytics |
| Data integration (iPaaS/ETL) | Movement and transformation |
| Master data management (MDM) | Golden records, governance |
| Enterprise search | Cross-system discovery |
| Workflow & BPM | Process automation |
| RPA & intelligent automation | Bot-based automation |
| Low-code / no-code | Citizen development |
| Field service management | Dispatch, mobile, parts |
| Warehouse management (WMS) | Inventory, fulfillment |
| Transportation management (TMS) | Freight, routing, settlement |
| Manufacturing execution (MES) | Production execution |
| Quality management (QMS) | CAPA, audits, compliance |
| Learning management (LMS) | Training delivery |
| Project & portfolio management (PPM) | Investment, delivery |
| Professional services automation (PSA) | Time, billing, utilization |
| Legal practice management | Matters, time, billing |
| Real estate & lease management | Portfolio, lease accounting |
| Facilities management (IWMS/CAFM) | Space, maintenance, services |
| Environmental, health & safety (EHS) | Compliance, incidents, training |
| Governance, risk & compliance (GRC) | Risk, controls, obligations |
| Third-party risk management | Vendor assessments |
| Business continuity | COOP, resilience planning |
| Crisis & emergency management | Response, communications |
| Customer experience (CX) | Surveys, analytics, orchestration |
| Employee experience (EX) | Intranet, services, listening |
| Revenue operations (RevOps) | Data, forecasting, process |
| Sales operations | Territory, comp, forecasting |
| Marketing operations | Data, process, technology |
| Finance operations | Close, reconciliation, reporting |
| Procurement operations | P2P, spend, compliance |
| Supply chain operations | Planning, execution, visibility |
| HR operations | Shared services, case management |
| Legal operations | Spend, matter, vendor |
| Security operations (SecOps) | Detection, response, orchestration |
| IT operations (ITOps) | Infrastructure, incidents, change |
| DevOps | CI/CD, IaC, observability |
| Data operations (DataOps) | Pipelines, quality, observability |
| Model operations (MLOps) | Training, serving, monitoring |
| AI operations (AIOps) | Incident, anomaly, automation |
| Cloud operations (CloudOps) | Cost, security, governance |
| Platform operations (PlatformOps) | Internal developer platform |
| FinOps | Cloud financial management |
| GreenOps | Carbon-aware operations |

---

## 42. Frontier & Emerging Categories

| Category | What It Is |
|---|---|
| AI agents & autonomous workflows | Goal-driven software agents |
| Physical AI data platforms | Robot data collection and training |
| World models | Predictive environment simulation |
| Spatial intelligence | 3D scene understanding |
| Embodied AI | Perception-action learning |
| Digital humans & avatars | Synthetic people, agents |
| Synthetic media & provenance | Generation and authenticity |
| Neurotechnology software | BCI, neural signal processing |
| Brain-computer interfaces | Decoding, stimulation control |
| Organ-on-chip software | Microphysiological systems |
| Longevity & healthspan | Biomarker, intervention tracking |
| Precision fermentation | Bioprocess and scale-up |
| Cultivated meat | Cell culture, media, regulation |
| Carbon removal (DAC) software | Monitoring, MRV, optimization |
| Enhanced geothermal | Subsurface modeling, drilling |
| Advanced nuclear (SMR) | Design, licensing, operations |
| Fusion software | Plasma control, simulation |
| Hydrogen economy | Production, storage, trading |
| Grid-edge intelligence | DER orchestration, markets |
| Autonomous logistics networks | Multi-modal orchestration |
| Orbital manufacturing | In-space production software |
| Space resource utilization | ISRU planning and modeling |
| Lunar & planetary operations | Surface ops, planning |
| Active debris removal | Capture, deorbit planning |
| In-space servicing | RPO, robotics, logistics |
| Quantum networking | QKD, entanglement distribution |
| Post-quantum migration | Crypto inventory, hybrid rollout |
| Neuromorphic computing | SNN toolchains, mapping |
| Photonic computing | Optical neural networks |
| Analog in-memory computing | Compiler and mapping |
| Molecular computing | DNA storage and compute |
| Nanotechnology design | Atomistic modeling, self-assembly |
| Metamaterials | EM and acoustic design |
| 4D printing | Programmable materials |
| Programmable matter | Reconfigurable systems |
| Swarm robotics | Collective behavior and control |
| Soft robotics | Compliant actuation and control |
| Micro-robotics | Medical and inspection microrobots |
| Bio-hybrid systems | Living-nonliving integration |
| Digital twins of humans | Physiology, treatment planning |
| Clinical digital twins | Patient-specific simulation |
| Autonomous laboratories | Self-driving experimentation |
| AI scientists | Hypothesis generation, experiment design |
| Scientific foundation models | Domain-specific pretraining |
| Materials discovery platforms | Generative and screening |
| Protein design | Generative protein engineering |
| Synthetic data for robotics | Sim-derived training corpora |
| Federated learning platforms | Cross-silo training |
| Privacy-preserving analytics | MPC, HE, differential privacy |
| Confidential AI | TEE-based inference and training |
| AI supply chain assurance | Model provenance, SBOM |
| AI incident response | Model failure, misuse response |
| Autonomous weapons governance | Compliance, oversight, audit |
| Human-machine teaming assurance | Trust, workload, explainability |
| Contested autonomy | EW-resilient, GNSS-denied operations |
| Anti-fragile systems | Resilience under attack |
| Zero-trust manufacturing | Supply chain and OT security |
| Cyber-physical systems security | Integrated IT/OT protection |
| Digital sovereignty platforms | Jurisdiction-bound data and compute |
| Data spaces | Federated, governed data sharing |
| Edge-native platforms | Disconnected, low-latency compute |
| Disconnected operations | DIL, store-and-forward |
| Tactical cloud | Deployable cloud infrastructure |
| Mesh networking platforms | MANET, resilient comms |
| Alternative PNT services | Terrain, celestial, signals-of-opportunity |
| Resilient timing | Holdover, monitoring, distribution |
| Spectrum situational awareness | RF mapping, interference detection |
| Electromagnetic battle management | Spectrum operations planning |
| Cognitive electronic warfare | Adaptive EW, ML-driven |
| Counter-swarm systems | Detection and defeat of drone swarms |
| Directed energy software | Control, targeting, safety |
| Hypersonic test & evaluation | Modeling, range instrumentation |
| Autonomy certification | Assurance cases, runtime monitoring |
| Runtime verification | Monitors, shields, simplex |
| Formal methods for autonomy | Verification of planners and controllers |
| Safety cases as code | Machine-checkable assurance |
| Digital engineering | Model-based acquisition and sustainment |
| Mission engineering | Capability integration and analysis |
| Capability portfolio management | Investment and tradeoffs |
| Open systems architecture | MOSA, modular interfaces |
| Government reference architectures | Standardized software frameworks |
| Cross-domain data fabrics | Secure, multi-level data sharing |
| Zero-trust defense architectures | Continuous verification |
| Software-defined everything | Virtualized, programmable infrastructure |
| Digital thread | End-to-end lifecycle data continuity |
| Industrial metaverse | Simulation-driven operations |
| Spatial computing | AR/VR/MR for work |
| Haptics & teleoperation | Touch feedback for remote work |
| Remote assistance platforms | Human-in-the-loop for autonomy |
| Fleet learning platforms | Cross-fleet improvement loops |
| Robot app stores | Skill and payload marketplaces |
| Autonomy marketplaces | Model and behavior exchange |
| Data unions & cooperatives | Collective data governance |
| Compute marketplaces | Spot, distributed, edge |
| Energy-aware computing | Carbon and cost scheduling |
| Circular computing | Refurbishment, reuse, recycling |
| Right-to-repair software | Diagnostics, parts, manuals |
| Digital product passports | Lifecycle and compliance data |
| Supply chain provenance | End-to-end traceability |
| Conflict-free sourcing | Minerals and materials assurance |
| Forced-labor screening | Supply chain risk detection |
| Deforestation monitoring | Commodity supply chain verification |
| Biodiversity net gain | Measurement and reporting |
| Nature-based solutions | Project monitoring and MRV |
| Blue carbon | Coastal ecosystem accounting |
| Soil carbon | Measurement, modeling, credits |
| Enhanced weathering | MRV and deployment |
| Ocean alkalinity enhancement | MRV and modeling |
| Biochar | Production and carbon accounting |
| Direct air capture | Operations and MRV |
| Carbon utilization | Product lifecycle accounting |
| Industrial symbiosis | Cross-plant resource matching |
| Circular supply chains | Reverse logistics, remanufacturing |
| Product-as-a-service | Usage billing and asset management |
| Shared mobility | Fleet, pricing, rebalancing |
| Autonomous delivery | Sidewalk robots, drones, vans |
| Middle-mile autonomy | Trucking and logistics |
| Warehouse automation orchestration | Multi-vendor robot coordination |
| Construction robotics | Site autonomy, progress capture |
| Agricultural robotics | Weeding, harvesting, scouting |
| Mining autonomy | Haul, drill, dispatch |
| Maritime autonomy | USV, inspection, survey |
| Inspection robotics | Energy, utilities, infrastructure |
| Healthcare robotics | Surgery, logistics, rehab |
| Laboratory robotics | Sample handling, assays |
| Service robotics | Hospitality, cleaning, delivery |
| Humanoid robotics | General-purpose labor |
| Exoskeletons & wearables | Worker augmentation |
| Prosthetics & assistive | Control and fitting |
| Telepresence robots | Remote presence and operation |
| Collaborative robots | Safe human-robot workcells |
| Mobile manipulators | Navigation plus manipulation |
| Swarm logistics | Collective transport |
| Reconfigurable robots | Modular, self-assembling |
| Self-healing systems | Fault recovery and repair |
| Predictive maintenance (cross-industry) | Condition-based intervention |
| Reliability engineering software | RCM, FMEA, RCA |
| Asset performance management | Health, risk, capital |
| Enterprise asset investment planning | Capital prioritization |
| Project controls | Cost, schedule, risk |
| Risk quantification | Probabilistic risk and insurance |
| Actuarial modeling (cross-industry) | Reserving, capital, pricing |
| Catastrophe modeling | Natural and man-made hazards |
| Climate risk analytics | Physical, transition, liability |
| Supply chain risk analytics | Disruption, geopolitical |
| Geopolitical risk intelligence | Country, sanctions, conflict |
| Political risk insurance tech | Underwriting and monitoring |
| Trade compliance analytics | Tariffs, rules of origin |
| Sanctions evasion detection | Dark fleet, shell companies |
| Financial crime intelligence | Network and transaction analytics |
| OSINT for compliance | Adverse media, beneficial ownership |
| Corporate registry analytics | Ownership and control mapping |
| Beneficial ownership verification | UBO discovery and screening |
| Know-your-supplier | Third-party due diligence |
| ESG data platforms | Ratings, metrics, controversies |
| Sustainability assurance | Audit and verification tooling |
| Climate disclosure automation | CSRD, ISSB, SEC |
| Water risk analytics | Basin, facility, supply chain |
| Biodiversity risk analytics | Dependency and impact |
| Nature-positive supply chains | Sourcing and restoration |
| Circularity measurement | Material flows, reuse, recycling |
| Product carbon footprint | LCA, EPD, scope 3 |
| Scope 3 supplier engagement | Data collection and targets |
| Carbon credit integrity | Registry, MRV, ratings |
| Voluntary carbon markets | Trading, retirement, claims |
| Compliance carbon markets | ETS, allowances, reporting |
| Renewable energy certificates | Tracking and claims |
| Guarantees of origin | Cross-border tracking |
| Clean energy procurement | PPA, VPPA, REC strategy |
| Energy attribute tracking | Granular certificates |
| 24/7 carbon-free energy | Hourly matching and reporting |
| Grid emissions forecasting | Marginal emissions signals |
| Carbon-aware scheduling | Workload and charging optimization |
| Building performance standards | Compliance and benchmarking |
| Industrial decarbonization | Roadmaps, modeling, MRV |
| Heat electrification | Design and control |
| Hydrogen blending | Injection, accounting, safety |
| Methane detection | Satellite, sensors, LDAR |
| Flaring reduction | Monitoring and reporting |
| CCUS project management | Capture, transport, storage |
| Underground storage monitoring | Seismic, pressure, leakage |
| Well integrity monitoring | Sensors and analytics |
| Pipeline integrity analytics | ILI, corrosion, leak detection |
| Dam safety monitoring | Instrumentation and analytics |
| Bridge structural health | Sensors and inspection |
| Tunnel monitoring | Convergence, ventilation, safety |
| Railway asset health | Track, rolling stock, signaling |
| Aviation fleet health | Engines, components, structures |
| Marine vessel health | Hull, machinery, corrosion |
| Wind turbine health | Blades, gearbox, yaw |
| Solar plant health | Inverters, soiling, faults |
| Battery health analytics | Degradation, safety, second life |
| Transformer health | DGA, thermal, partial discharge |
| Switchgear monitoring | Partial discharge, temperature |
| Cable monitoring | Partial discharge, thermal, faults |
| Substation automation | IEC 61850, protection, control |
| Protection coordination | Settings, studies, event analysis |
| Fault location & restoration | OMS, FLISR |
| Outage analytics | Reliability, SAIDI/SAIFI |
| Vegetation management analytics | LiDAR, risk, work planning |
| Wildfire ignition risk | Weather, fuel, asset, operations |
| Public safety power shutoff | Decision support, communication |
| Grid resilience planning | Hazard, vulnerability, investment |
| Hosting capacity analysis | DER interconnection |
| Interconnection queue management | Studies, timelines, transparency |
| DER aggregation & dispatch | VPP, markets, optimization |
| Microgrid design & control | Islanding, optimization, resilience |
| Virtual power plant platforms | Aggregation, bidding, settlement |
| Demand response management | Enrollment, dispatch, settlement |
| Building-to-grid integration | Load flexibility, signals |
| EV fleet charging optimization | Depot, load, tariffs |
| Vehicle-to-grid aggregation | Bidirectional markets |
| Hydrogen refueling management | Dispensing, safety, accounting |
| Industrial demand flexibility | Load shifting, markets |
| Energy efficiency program management | Rebates, verification, reporting |
| Measurement & verification (M&V) | IPMVP, savings verification |
| Utility customer engagement | Programs, alerts, education |
| Low-income energy assistance | Eligibility, enrollment, reporting |
| Utility billing & CIS | Meter-to-cash, customer service |
| Rate design & analytics | Tariffs, cost of service, equity |
| Regulatory filing management | Rate cases, testimony, data |
| Utility performance benchmarking | Reliability, cost, customer |
| Smart meter analytics | Consumption, outages, tamper |
| Non-revenue water analytics | Leak, theft, metering |
| Water demand forecasting | Climate, growth, conservation |
| Water quality compliance | Sampling, reporting, exceedance |
| Wastewater process optimization | Aeration, dosing, energy |
| Biosolids & biogas management | Production, energy, disposal |
| Stormwater compliance | Monitoring, reporting, MS4 |
| Flood forecasting & warning | Models, alerts, evacuation |
| Drought monitoring & response | Indicators, restrictions, communication |
| Wildfire smoke monitoring | Air quality, public health alerts |
| Air quality management | Monitoring, modeling, permits |
| Industrial emissions monitoring | CEMS, reporting, compliance |
| Environmental permitting | Applications, conditions, compliance |
| Remediation management | Site characterization, cleanup, reporting |
| Brownfield redevelopment | Assessment, incentives, risk |
| Environmental due diligence | Phase I/II, liability |
| Natural resource damage assessment | Injury, restoration, compensation |
| Conservation easement management | Parcels, monitoring, enforcement |
| Land trust management | Properties, stewardship, funding |
| Park & recreation management | Facilities, programs, permits |
| Wildlife management | Population, habitat, harvest |
| Invasive species management | Detection, treatment, reporting |
| Forest fire management | Fuel, detection, suppression |
| Timber harvest management | Planning, inventory, compliance |
| Reforestation monitoring | Survival, growth, carbon |
| Mangrove & wetland restoration | Monitoring, MRV, finance |
| Coral reef monitoring | Health, bleaching, restoration |
| Fisheries stock assessment | Models, data, quotas |
| Aquaculture environmental monitoring | Water quality, benthic, escapes |
| Marine mammal monitoring | Acoustics, vessel, mitigation |
| Underwater inspection | ROV, AUV, imagery, analytics |
| Subsea infrastructure monitoring | Pipelines, cables, structures |
| Offshore wind operations | O&M, inspection, logistics |
| Offshore oil & gas operations | Production, safety, logistics |
| Port decarbonization | Emissions, electrification, fuels |
| Shipping decarbonization | Fuels, efficiency, compliance |
| Aviation decarbonization | SAF, efficiency, CORSIA |
| Trucking decarbonization | EV, hydrogen, routing |
| Rail decarbonization | Electrification, hydrogen, efficiency |
| Mining decarbonization | Electrification, renewables, haulage |
| Steel decarbonization | Hydrogen, EAF, CCUS |
| Cement decarbonization | Clinker, CCUS, efficiency |
| Chemicals decarbonization | Feedstock, heat, CCUS |
| Aluminum decarbonization | Inert anodes, recycling, renewables |
| Pulp & paper decarbonization | Energy, efficiency, bioproducts |
| Food system decarbonization | Regenerative ag, supply chain |
| Built environment decarbonization | Retrofits, heat pumps, materials |
| Data center sustainability | PUE, cooling, carbon-aware compute |
| Cloud carbon accounting | Emissions attribution, reporting |
| Software carbon intensity | Measurement, optimization |
| Sustainable AI | Efficiency, data, hardware lifecycle |
| Circular electronics | Take-back, refurb, recycling |
| Battery recycling | Collection, logistics, recovery |
| Critical minerals traceability | Mining to battery to recycling |
| Rare earth supply chain | Separation, processing, alternatives |
| Semiconductor supply chain resilience | Materials, fabs, packaging |
| Pharmaceutical supply chain resilience | APIs, excipients, manufacturing |
| Medical device supply chain | Components, sterilization, distribution |
| Defense industrial base | Surge, capacity, obsolescence |
| Aerospace supply chain | Certification, quality, traceability |
| Automotive supply chain | Tiered suppliers, chips, recalls |
| Food supply chain resilience | Sourcing, cold chain, buffers |
| Agricultural supply chain | Inputs, harvest, logistics |
| Water infrastructure resilience | Aging assets, climate, funding |
| Energy infrastructure resilience | Grid, pipelines, storage |
| Telecommunications resilience | Outages, roaming, restoration |
| Financial infrastructure resilience | Payments, clearing, cyber |
| Public safety communications | Interoperability, coverage, resilience |
| Emergency logistics | Staging, distribution, tracking |
| Humanitarian supply chain | Procurement, warehousing, last mile |
| Disaster debris management | Assessment, removal, disposal |
| Disaster recovery finance | Grants, insurance, rebuilding |
| Climate migration planning | Modeling, services, integration |
| Urban resilience planning | Heat, flood, infrastructure |
| Heat island monitoring | Sensors, modeling, interventions |
| Urban tree canopy management | Inventory, planting, maintenance |
| Green stormwater infrastructure | Design, monitoring, maintenance |
| Transit-oriented development | Planning, modeling, finance |
| Affordable housing finance | Underwriting, compliance, reporting |
| Community development finance | Lending, impact, compliance |
| Small business lending | Underwriting, servicing, compliance |
| Agricultural lending | Crop, equipment, land, risk |
| Trade finance digitization | Documents, verification, fraud |
| Supply chain finance platforms | Receivables, payables, risk |
| Invoice factoring | Verification, risk, settlement |
| Equipment leasing & financing | Underwriting, servicing, residual |
| Fleet financing | Underwriting, telematics, risk |
| Insurance distribution digitization | Quotes, bind, servicing |
| Claims digitization | FNOL, triage, estimation |
| Parametric insurance platforms | Triggers, data, payout |
| Embedded insurance | APIs, distribution, compliance |
| Microinsurance | Distribution, pricing, claims |
| Takaful & Islamic finance | Sharia compliance, profit sharing |
| Islamic banking software | Murabaha, ijara, sukuk |
| Sukuk & Islamic capital markets | Issuance, trading, compliance |
| Zakat & charitable giving | Calculation, distribution, reporting |
| Remittances & cross-border | Corridors, FX, compliance |
| Migrant worker finance | Payroll, remittance, benefits |
| Diaspora engagement | Payments, investment, services |
| Digital public infrastructure | ID, payments, data exchange |
| Digital ID systems | Enrollment, authentication, federation |
| Civil registration | Birth, death, marriage, identity |
| Payments interoperability | Rails, switches, standards |
| Data exchange platforms | Consent-based sharing, APIs |
| Open finance | Account aggregation, consent, APIs |
| Open insurance | Data sharing, standards |
| Open banking | APIs, consent, payments |
| Embedded payments | Platforms, marketplaces, software |
| Vertical SaaS payments | Industry-specific payment flows |
| Merchant of record | Tax, compliance, payments |
| Payment orchestration | Routing, retries, reconciliation |
| Subscription payments | Recurring, retries, recovery |
| Marketplace payouts | Split payments, KYC, tax |
| Cross-border payouts | FX, compliance, rails |
| Payroll payments | Disbursement, compliance, tax |
| Gig worker payments | Instant pay, compliance, benefits |
| Creator payouts | Royalties, splits, tax reporting |
| Affiliate payouts | Tracking, fraud, tax |
| Rebate & incentive payments | Claims, validation, disbursement |
| Government disbursements | Benefits, stimulus, fraud control |
| Insurance payouts | Claims, fraud, settlement |
| Loan disbursements | Origination, servicing, compliance |
| Trade settlement | Matching, confirmation, netting |
| Securities settlement | T+1, CSDR, fails management |
| FX settlement | CLS, netting, risk |
| Derivatives clearing | Margin, collateral, novation |
| CCP risk management | Default, waterfall, stress |
| Collateral optimization | Eligibility, haircuts, mobility |
| Securities lending | Inventory, recalls, fees |
| Repo & financing | Matching, collateral, settlement |
| Prime brokerage | Financing, custody, reporting |
| Fund administration | NAV, TA, compliance |
| Transfer agency | Investor records, payments |
| Investor onboarding | KYC, AML, suitability |
| Fund distribution | Platforms, intermediaries, reporting |
| Private markets | Deal flow, portfolio, reporting |
| Venture capital | Deal sourcing, portfolio, LP reporting |
| Private equity | Deal execution, portfolio ops, reporting |
| Real assets | Infrastructure, real estate, natural resources |
| Infrastructure investing | Origination, asset management, ESG |
| Project finance | Modeling, covenants, reporting |
| Public-private partnerships | Structuring, monitoring, reporting |
| Sovereign wealth funds | Portfolio, governance, reporting |
| Pension funds | Asset allocation, liability, reporting |
| Endowments & foundations | Spending, investment, grants |
| Family offices | Consolidated reporting, wealth, operations |
| Wealth transfer & succession | Estate, trusts, tax |
| Trust & estate administration | Accounting, distributions, compliance |
| Philanthropic advising | Strategy, grants, impact |
| Impact investing | Measurement, reporting, verification |
| Development finance | Portfolio, impact, compliance |
| Climate finance | Project finance, MRV, blended |
| Carbon finance | Credits, derivatives, registry |
| Nature finance | Biodiversity credits, offsets |
| Biodiversity credits | Measurement, verification, trading |
| Water credits | Trading, accounting, verification |
| Habitat banking | Mitigation, credits, monitoring |
| Conservation finance | Trusts, easements, funding |
| Payment for ecosystem services | Contracts, monitoring, payments |
| Results-based finance | Verification, disbursement |
| Outcomes-based contracting | Measurement, payment, risk |
| Social impact bonds | Structuring, measurement, repayment |
| Development impact bonds | Donors, investors, outcomes |
| Blended finance | Structuring, guarantees, concessional |
| Guarantees & credit enhancement | Underwriting, monitoring |
| Political risk insurance | Underwriting, monitoring, claims |
| Export credit agencies | Financing, guarantees, compliance |
| Multilateral development banks | Procurement, safeguards, reporting |
| Sovereign lending | Debt sustainability, compliance |
| Debt restructuring | Negotiation, modeling, reporting |
| Sovereign debt transparency | Registries, reporting, analytics |
| Capital adequacy (sovereign) | Stress, scenarios, planning |
| Fiscal transparency | Reporting, open budgets, audit |
| Public financial management | Budget, accounting, reporting |
| Government accounting | IPSAS, consolidation, reporting |
| Tax administration digitization | Filing, assessment, collections |
| Customs digitization | Declarations, risk, clearance |
| Trade facilitation | Single window, documents, standards |
| Port community systems | Stakeholder data exchange |
| Single window platforms | Cross-border document exchange |
| E-invoicing | Clearance, reporting, compliance |
| Digital tax reporting | Real-time, SAF-T, mandates |
| Tax technology (corporate) | Automation, data, compliance |
| Tax controversy & audit defense | Documentation, analytics |
| Transfer pricing documentation | Benchmarking, files, reporting |
| Global minimum tax compliance | Pillar Two calculations, reporting |
| BEPS compliance | Country-by-country reporting |
| CRS & FATCA reporting | Classification, reporting |
| Withholding tax automation | Determination, treaty relief |
| Tax exemption management | Certificates, validation |
| VAT/GST compliance | Calculation, filing, e-invoicing |
| Sales tax automation | Nexus, calculation, filing |
| Excise tax management | Calculation, reporting |
| Customs valuation | Determination, documentation |
| Rules of origin management | Qualification, documentation |
| Duty drawback | Claims, recovery |
| Trade preference programs | Eligibility, certification |
| Sanctions compliance (trade) | Screening, licenses, reporting |
| Export control classification | ECCN, jurisdiction, licenses |
| Deemed export compliance | Access controls, training |
| Technology control plans | Procedures, access, audits |
| Foreign ownership & control | CFIUS, mitigation, compliance |
| Foreign investment screening | Filings, risk, mitigation |
| Industrial security (FOCI) | Mitigation, governance, reporting |
| Facility security clearance | Compliance, inspections, reporting |
| Personnel security | Clearances, investigations, continuous evaluation |
| Insider threat programs | Detection, reporting, mitigation |
| Counterintelligence | Threat, investigations, awareness |
| Security awareness & training | Campaigns, testing, reporting |
| Ethics & compliance training | Content, tracking, certification |
| Anti-corruption due diligence | Third-party, red flags, monitoring |
| Third-party risk (integrity) | Screening, monitoring, audits |
| Whistleblower programs | Intake, investigation, reporting |
| Investigations management | Cases, evidence, outcomes |
| Litigation hold & e-discovery | Preservation, collection, review |
| Regulatory inquiry response | Intake, tracking, production |
| Audit & assurance (internal) | Planning, testing, findings |
| External audit support | PBC lists, analytics, sampling |
| SOX compliance | Controls, testing, certification |
| Internal controls management | Design, testing, remediation |
| Segregation of duties | Analysis, enforcement, monitoring |
| Access certification | Reviews, remediation, evidence |
| Privileged access governance | Inventory, review, monitoring |
| Change management controls | Approval, testing, evidence |
| IT general controls | Access, change, operations |
| Business process controls | Design, testing, monitoring |
| Continuous controls monitoring | Automation, alerts, remediation |
| Risk & control self-assessment | RCSA, KRIs, reporting |
| Operational risk management | Loss events, scenarios, capital |
| Model risk management | Inventory, validation, governance |
| Third-party risk (operational) | Assessments, monitoring, exits |
| Resilience & continuity | BIA, RTO/RPO, testing |
| Crisis management | Playbooks, communications, exercises |
| Incident response (cyber) | Detection, containment, recovery |
| Breach notification | Legal, regulatory, communications |
| Cyber insurance | Underwriting, claims, risk |
| Captive insurance | Formation, management, compliance |
| Self-insurance programs | Retention, claims, reporting |
| Warranty & extended service | Registration, claims, reserves |
| Product recall management | Notification, recovery, reporting |
| Product liability defense | Claims, evidence, analytics |
| Class action administration | Notice, claims, disbursement |
| Settlement administration | Claims, distribution, reporting |
| Bankruptcy & restructuring | Claims, plans, distributions |
| Receivership & liquidation | Assets, creditors, reporting |
| Trust & fiduciary accounting | Trust accounting, reporting, compliance |
| Escrow & paying agent | Disbursement, compliance, reporting |
| Collateral agency | Perfection, monitoring, release |
| Trustee services | Covenants, reporting, defaults |
| Agency & servicing (loans) | Payments, escrow, default |
| Loan servicing (commercial) | Covenants, reporting, workouts |
| Special servicing | Default, modification, foreclosure |
| Mortgage servicing rights | Valuation, hedging, servicing |
| Servicer oversight | Compliance, audits, reporting |
| Vendor oversight (servicing) | Performance, compliance, risk |
| Quality control (mortgage) | Reviews, repurchase, remediation |
| Repurchase & indemnification | Claims, defense, settlement |
| Mortgage insurance | Underwriting, claims, rescission |
| Title insurance | Search, underwriting, claims |
| Flood insurance | Mapping, underwriting, claims |
| Crop insurance | Underwriting, claims, subsidies |
| Catastrophe claims | Surge, estimation, settlement |
| Parametric claims | Triggers, verification, payout |
| Claims fraud analytics | Detection, investigation, recovery |
| Subrogation | Identification, pursuit, recovery |
| Salvage & recovery | Disposition, auction, proceeds |
| Total loss valuation | Comparables, adjustment, settlement |
| Repair network management | Vetting, pricing, quality |
| Parts supply chain (insurance) | Sourcing, logistics, alternatives |
| Rental & mobility (claims) | Booking, reimbursement, management |
| Medical bill review | Coding, pricing, negotiation |
| Workers' comp medical management | Networks, utilization, outcomes |
| Disability management | Claims, return-to-work, accommodations |
| Absence management | FMLA, ADA, leaves, compliance |
| Occupational health | Surveillance, fitness, records |
| Workplace safety analytics | Incidents, leading indicators, risk |
| Contractor safety management | Prequalification, orientations, audits |
| Industrial hygiene management | Exposure, sampling, controls |
| Ergonomics | Assessment, design, training |
| Behavioral safety | Observation, coaching, reporting |
| Process safety (cross-industry) | PSM, PHA, MOC, audits |
| Emergency response planning | Hazards, resources, exercises |
| Crisis communications | Stakeholders, channels, messaging |
| Business continuity | BIA, plans, testing, maintenance |
| Disaster recovery (IT) | Backups, replication, failover |
| Cyber resilience | Detection, response, recovery |
| Incident command | ICS, roles, resources |
| Public warning | Alerts, sirens, mobile, media |
| Evacuation management | Routes, shelters, tracking |
| Mass care & sheltering | Registration, needs, supplies |
| Disaster case management | Needs, services, recovery plans |
| Disaster housing | Temporary, repairs, placement |
| Disaster loans & grants | Application, eligibility, disbursement |
| Disaster debris | Assessment, contracts, disposal |
| Disaster logistics | Staging, distribution, tracking |
| Donations management | Intake, sorting, distribution |
| Volunteer coordination | Registration, deployment, tracking |
| Animal rescue & sheltering | Evacuation, care, reunification |
| Fatality management | Recovery, identification, records |
| Infrastructure damage assessment | Inspection, estimation, reporting |
| Recovery planning | Priorities, funding, projects |
| Hazard mitigation planning | Risk, actions, funding |
| Climate adaptation planning | Hazards, vulnerability, actions |
| Resilient infrastructure finance | Grants, bonds, insurance |
| Catastrophe risk modeling | Hazard, exposure, vulnerability |
| Flood risk modeling | Mapping, depth, damage |
| Wildfire risk modeling | Fuel, weather, spread, damage |
| Earthquake risk modeling | Shaking, liquefaction, damage |
| Wind & storm surge modeling | Hazard, damage, claims |
| Hail risk modeling | Swath, damage, claims |
| Drought risk modeling | Severity, impact, insurance |
| Crop yield modeling | Weather, growth, forecasts |
| Weather forecasting | Numerical models, nowcasting |
| Climate projection | Scenarios, downscaling, impacts |
| Weather risk analytics | Operations, logistics, energy |
| Parametric weather products | Triggers, pricing, settlement |
| Climate risk disclosure | Physical, transition, scenario |
| Transition risk analytics | Policy, technology, markets |
| Stranded asset analysis | Fossil fuels, real estate, infrastructure |
| Climate litigation analytics | Cases, trends, exposure |
| ESG controversy monitoring | Media, NGO, regulatory |
| Supply chain ESG risk | Screening, audits, remediation |
| Human rights due diligence | Risk, remediation, reporting |
| Modern slavery compliance | Due diligence, disclosure |
| Conflict minerals compliance | Smelter verification, reporting |
| Forced labor import bans | Traceability, detention, compliance |
| UFLPA compliance | Entity list, documentation, detention |
| Deforestation regulation (EUDR) | Geolocation, due diligence, reporting |
| CBAM compliance | Emissions, embedded carbon, declarations |
| Product compliance (global) | RoHS, REACH, Prop 65, packaging |
| Extended producer responsibility | Registration, reporting, fees |
| Packaging compliance | Labeling, recyclability, reporting |
| Right-to-repair compliance | Parts, manuals, diagnostics |
| Accessibility compliance | WCAG, ADA, EN 301 549 |
| Digital accessibility testing | Automated, manual, remediation |
| Language access compliance | Translation, interpretation, notices |
| Records retention compliance | Schedules, holds, disposition |
| FOIA & public records | Requests, redaction, release |
| Privacy compliance (global) | GDPR, CCPA, LGPD, PIPL |
| Data localization compliance | Residency, transfers, sovereignty |
| Cross-border data transfer | SCCs, adequacy, impact assessments |
| Consent management (global) | TCF, GPC, signals, records |
| Cookie & tracking compliance | Scanning, consent, blocking |
| Adtech privacy compliance | Identity, consent, measurement |
| Children's privacy | COPPA, age assurance, parental consent |
| Student privacy | FERPA, state laws, EdTech |
| Health privacy | HIPAA, GDPR health, research |
| Financial privacy | GLBA, FCRA, open banking |
| Employee privacy | Monitoring, consent, works councils |
| Biometric privacy | BIPA, consent, retention |
| AI privacy | Training data, inference, consent |
| Data subject rights | Intake, verification, fulfillment |
| Privacy impact assessments | DPIA, PIA, risk |
| Records of processing | ROPA, mapping, maintenance |
| Data protection officers | Workflows, reporting, oversight |
| Privacy incident response | Notification, documentation, remediation |
| Privacy training | Content, tracking, attestation |
| Vendor privacy assessments | Questionnaires, risk, contracts |
| Privacy-by-design tooling | Requirements, reviews, testing |
| Pseudonymization & anonymization | Techniques, validation, risk |
| Synthetic data (privacy) | Generation, validation, utility |
| Differential privacy | Mechanism selection, budgeting |
| Federated analytics | Cross-silo computation |
| Secure multi-party computation | Protocols, deployment, performance |
| Homomorphic encryption | Libraries, performance, use cases |
| Trusted execution environments | Enclaves, attestation, orchestration |
| Confidential computing (cloud) | Encrypted memory, attestation |
| Zero-knowledge proofs | Circuits, proving, verification |
| Verifiable credentials | Issuance, wallets, verification |
| Decentralized identity | DIDs, resolvers, credentials |
| Self-sovereign identity | Wallets, consent, recovery |
| Age assurance | Estimation, verification, privacy |
| Content provenance | C2PA, watermarking, signatures |
| Deepfake detection | Media forensics, provenance |
| Synthetic media policy | Labeling, moderation, disclosure |
| Platform trust & safety | Policy, enforcement, appeals |
| Content moderation (scale) | Classification, human review, appeals |
| Child safety online | Detection, reporting, prevention |
| CSAM detection & reporting | Hashing, reporting, compliance |
| Terrorist content regulation | Detection, removal, reporting |
| Copyright enforcement | Detection, takedown, disputes |
| Trademark enforcement | Monitoring, takedown, disputes |
| Counterfeit detection (online) | Listing, image, seller analytics |
| Brand protection | Monitoring, enforcement, reporting |
| Anti-piracy | Watermarking, monitoring, takedown |
| Fraud (platform) | Fake accounts, reviews, transactions |
| Account takeover prevention | Risk signals, step-up auth |
| Bot detection | Behavioral, device, network |
| Spam & abuse detection | Content, behavior, reputation |
| Harassment & threat detection | Moderation, escalation, safety |
| Misinformation detection | Claim, source, propagation |
| Election integrity | Disinformation, interference, auditing |
| Adversarial influence detection | Networks, coordinated behavior |
| Open-source intelligence (commercial) | Collection, analysis, monitoring |
| Due diligence (commercial) | Background, integrity, litigation |
| Corporate investigations | Fraud, misconduct, asset tracing |
| Asset tracing & recovery | Investigations, legal, recovery |
| Litigation finance analytics | Case valuation, portfolio, risk |
| Legal analytics | Judges, outcomes, counsel |
| Patent litigation analytics | Assertion, PTAB, damages |
| IP valuation | Patents, trademarks, portfolios |
| Technology transfer | Licensing, spinouts, compliance |
| University-industry partnerships | Contracts, IP, compliance |
| Research security | Foreign interference, disclosure, compliance |
| Export control (research) | Fundamental research, deemed exports |
| Conflict of interest management | Disclosures, reviews, mitigation |
| Research integrity | Misconduct, data, reproducibility |
| Clinical research compliance | GCP, IRB, informed consent |
| Human subjects protection | Protocols, consent, oversight |
| Animal research compliance | IACUC, welfare, reporting |
| Biosafety & biosecurity | Risk assessment, containment, governance |
| Dual-use research oversight | Review, mitigation, policy |
| Chemical safety & security | Inventory, controls, reporting |
| Radiation safety | Licensing, dosimetry, waste |
| Laser safety | Classification, controls, training |
| Electrical safety | Arc flash, LOTO, compliance |
| Machine safety | Guarding, interlocks, risk assessment |
| Functional safety (cross-industry) | IEC 61508, SIL, lifecycle |
| Safety instrumented systems | Design, verification, maintenance |
| Alarm management | Rationalization, performance |
| Human factors engineering | Design, evaluation, workload |
| Usability engineering | Formative, summative, validation |
| Human reliability analysis | Task, error, performance |
| Safety culture assessment | Surveys, interviews, indicators |
| Safety management systems | ICAO, OSHA, ISO 45001 |
| Environmental management systems | ISO 14001, EMS |
| Energy management systems | ISO 50001, EnMS |
| Quality management systems | ISO 9001, AS9100, IATF 16949 |
| Information security management | ISO 27001, SOC 2 |
| Privacy information management | ISO 27701 |
| AI management systems | ISO 42001 |
| Business continuity management | ISO 22301 |
| Asset management systems | ISO 55001 |
| Service management | ISO 20000, ITIL |
| Anti-bribery management | ISO 37001 |
| Compliance management systems | ISO 37301 |
| Occupational health & safety | ISO 45001 |
| Food safety management | ISO 22000, FSSC 22000 |
| Medical device quality | ISO 13485 |
| Automotive quality | IATF 16949 |
| Aerospace quality | AS9100 |
| Defense quality | AS9100, NADCAP |
| Nuclear quality | 10 CFR 50 Appendix B, NQA-1 |
| Laboratory competence | ISO/IEC 17025 |
| Certification body competence | ISO/IEC 17065 |
| Inspection body competence | ISO/IEC 17020 |
| Product certification | ISO/IEC 17067 |
| Conformity assessment | Testing, inspection, certification |
| Accreditation management | Scopes, assessments, surveillance |
| Standards development | Committees, ballots, publication |
| Regulatory affairs | Submissions, interactions, strategy |
| Regulatory intelligence | Tracking, analysis, alerts |
| Regulatory submissions | Authoring, publishing, validation |
| Regulatory information management | Product, registration, lifecycle |
| Labeling management | Content, approval, artwork |
| Artwork management | Design, review, versioning |
| Promotional review | Medical, legal, regulatory |
| Medical affairs | Publications, MSL, advisory |
| Market access | Payer, HTA, reimbursement |
| Health economics | Cost-effectiveness, budget impact |
| Real-world evidence | Data, studies, submissions |
| Patient engagement | Programs, support, adherence |
| Patient advocacy | Relations, partnerships, policy |
| Clinical trial diversity | Planning, enrollment, reporting |
| Decentralized trials | Technology, logistics, oversight |
| Site activation | Feasibility, contracts, startup |
| Clinical supply chain | Forecasting, packaging, distribution |
| Comparator sourcing | Procurement, logistics, compliance |
| Randomization & supply | RTSM, IRT, unblinding |
| Clinical data management | EDC, cleaning, locks |
| Statistical programming | SAS, CDISC, submissions |
| Biostatistics | Design, analysis, reporting |
| Medical writing | Protocols, reports, submissions |
| Regulatory publishing | eCTD, submissions, validation |
| Pharmacovigilance | ICSR, signals, risk management |
| Drug safety | Aggregate reporting, REMS |
| Quality assurance (GxP) | Audits, inspections, CAPA |
| Validation (GxP) | CSV, process, cleaning, methods |
| Data integrity (GxP) | ALCOA+, audit trail, controls |
| Laboratory quality | ISO 17025, method validation |
| Biobanking | Consent, storage, distribution |
| Sample logistics | Chain of custody, cold chain |
| Clinical laboratory | LIS, results, accreditation |
| Anatomic pathology | Workflow, imaging, reporting |
| Radiology | PACS, reporting, AI triage |
| Cardiology | ECG, echo, cath lab, reporting |
| Oncology | Tumor boards, regimens, trials |
| Genomics (clinical) | Variant interpretation, reporting |
| Genetic counseling | Pedigree, risk, documentation |
| Pharmacogenomics | Interpretation, decision support |
| Precision medicine | Cohorts, biomarkers, therapies |
| Companion diagnostics | Development, regulation, pairing |
| Digital therapeutics | Prescription, evidence, reimbursement |
| Remote therapeutic monitoring | Devices, data, billing |
| Hospital at home | Logistics, monitoring, escalation |
| Care at home | Scheduling, documentation, compliance |
| Home health | OASIS, billing, compliance |
| Hospice | Eligibility, care, family support |
| Palliative care | Symptoms, goals, coordination |
| Behavioral health | Assessments, treatment, prescribing |
| Substance use disorder | Screening, treatment, recovery |
| Assertive community treatment | Team-based care, documentation |
| Crisis services | 988, mobile response, stabilization |
| Suicide prevention | Screening, safety planning, follow-up |
| Child & adolescent psychiatry | Assessments, family, schools |
| Eating disorders | Assessment, treatment, monitoring |
| Autism services | Assessment, therapy, outcomes |
| Developmental disabilities | Support plans, compliance, billing |
| Long-term services & supports | Assessment, care, Medicaid |
| Home- and community-based services | Waivers, documentation, billing |
| Intellectual & developmental disability | Person-centered plans, reporting |
| Traumatic brain injury | Rehab, cognitive, community |
| Spinal cord injury | Rehab, assistive tech, independence |
| Prosthetics & orthotics | Fitting, billing, outcomes |
| Durable medical equipment | Ordering, delivery, compliance |
| Home infusion | Scheduling, nursing, billing |
| Specialty pharmacy | Prior auth, adherence, support |
| Infusion centers | Scheduling, drugs, billing |
| Ambulatory surgery centers | Scheduling, billing, quality |
| Physician practices | EHR, billing, operations |
| Dental practices | Charting, imaging, billing |
| Optometry & ophthalmology | Imaging, refraction, billing |
| Dermatology | Imaging, documentation, billing |
| Orthopedics | Imaging, implants, outcomes |
| Cardiology practices | Testing, devices, billing |
| Oncology practices | Regimens, drugs, billing |
| Pediatrics | Growth, vaccines, billing |
| OB/GYN | Prenatal, delivery, billing |
| Fertility clinics | Cycles, labs, billing |
| Veterinary specialty | Referrals, imaging, billing |
| Animal shelters | Intake, outcomes, compliance |
| Wildlife rehabilitation | Intake, release, reporting |
| Zoos & aquariums | Animals, records, accreditation |
| Aquaculture health | Disease, treatments, reporting |
| Livestock health | Herd records, treatments, compliance |
| Poultry health | Flock records, biosecurity |
| Swine health | Herd records, biosecurity |
| Dairy health | Milk quality, mastitis, records |
| Beef cattle health | Herd health, records, traceability |
| Sheep & goat health | Flock health, records |
| Equine health | Records, imaging, competition |
| Companion animal health | Records, vaccines, billing |
| Veterinary diagnostics | Labs, imaging, reporting |
| Animal food & feed safety | Formulation, compliance, traceability |
| Pet food compliance | Labeling, claims, safety |
| Animal drug regulation | Approvals, labeling, residues |
| Animal welfare | Standards, audits, certification |
| Aquaculture certification | Standards, audits, traceability |
| Fisheries certification | MSC, audits, traceability |
| Forestry certification | FSC, PEFC, audits, chain of custody |
| Palm oil certification | RSPO, traceability, compliance |
| Cocoa & coffee traceability | Sourcing, child labor, deforestation |
| Cotton traceability | Sourcing, forced labor, sustainability |
| Textile sustainability | Materials, water, chemicals, circularity |
| Apparel compliance | Labor, chemicals, sourcing |
| Footwear compliance | Materials, labor, sourcing |
| Electronics compliance | Materials, conflict minerals, e-waste |
| Battery compliance | Materials, safety, recycling |
| Automotive compliance | Emissions, safety, recall |
| Aerospace compliance | Airworthiness, quality, export |
| Defense compliance | ITAR, CMMC, NDAA, FMS |
| Marine compliance | IMO, class, emissions, safety |
| Rail compliance | Safety, interoperability, emissions |
| Construction compliance | Codes, permits, safety |
| Energy compliance | Grid, safety, emissions, markets |
| Telecom compliance | Spectrum, intercept, accessibility |
| Broadcasting compliance | Licensing, content, advertising |
| Financial compliance | Capital, conduct, reporting |
| Insurance compliance | Solvency, market conduct, reporting |
| Healthcare compliance | Privacy, billing, quality, safety |
| Education compliance | Privacy, accreditation, reporting |
| Research compliance | Human subjects, animals, export |
| Environmental compliance | Permits, emissions, waste |
| Workplace compliance | Safety, labor, immigration |
| Trade compliance | Export, import, sanctions |
| Privacy compliance | Global privacy and data protection |
| AI compliance | EU AI Act, NIST, ISO 42001 |
| Accessibility compliance | Global accessibility standards |
| Content compliance | Moderation, copyright, CSAM |
| Advertising compliance | Claims, disclosures, targeting |
| Marketing compliance | Consent, preferences, transparency |
| Sales compliance | Licensing, disclosures, conduct |
| Service compliance | SLAs, consumer protection |
| Product compliance | Safety, labeling, materials |
| Supply chain compliance | Labor, environment, traceability |
| Third-party compliance | Due diligence, monitoring, audits |
| Board & governance compliance | Fiduciary, disclosure, ethics |
| Securities compliance | Disclosure, trading, reporting |
| Tax compliance | Global tax reporting and filing |
| Accounting compliance | GAAP, IFRS, statutory |
| Audit compliance | Internal and external audit |
| Records compliance | Retention, legal hold, disposition |
| Information governance | Classification, lifecycle, access |
| eDiscovery compliance | Preservation, production, sanctions |
| Litigation compliance | Holds, privileges, disclosures |
| Investigation compliance | Rights, privacy, evidence |
| Employment compliance | Labor, immigration, benefits |
| Immigration compliance | Visas, I-9, sponsorship |
| Benefits compliance | ERISA, ACA, COBRA |
| Payroll compliance | Multi-state, global, tax |
| Equity compliance | Securities, tax, reporting |
| Retirement plan compliance | ERISA, fiduciary, reporting |
| Union & labor compliance | NLRA, bargaining, reporting |
| Workplace safety compliance | OSHA, MSHA, state plans |
| Workers' comp compliance | Coverage, claims, reporting |
| Immigration worksite compliance | I-9, E-Verify, audits |
| Global mobility compliance | Tax, immigration, payroll |
| Data residency compliance | Localization, transfers, sovereignty |
| Cloud compliance | FedRAMP, StateRAMP, C5, IRAP |
| Sector compliance | HIPAA, PCI, FISMA, NERC CIP |
| Certification compliance | SOC 2, ISO, CMMC, FedRAMP |
| Continuous compliance | Monitoring, evidence, remediation |

---

**End of list.** This covers infrastructure, data, DevOps, security, identity, AI, robotics, embedded/OS, simulation, financial, economic, legal/GRC, defense/intelligence, space, government, healthcare/life sciences, education, manufacturing, supply chain, energy/climate, agriculture/food/ocean, construction/real estate, transportation/automotive, aviation/maritime/rail, telecom, media/gaming, retail/CPG, marketing/sales/CX, HR/workforce, collaboration, low-code/automation, semiconductor/electronics, scientific/lab, quantum/photonics, nonprofit/civic, consumer/lifestyle, cross-cutting platforms, OS/firmware, compliance/certification, business models, functional categories, and frontier/emerging categories.

# Awesome-Automated-Cyber-Recovery

## Top Automated Cyber Recovery Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated Cyber Recovery Runbooks, Clean-Room Orchestration, Disaster Recovery Automation, Infrastructure-as-Code Failover & Immutable Restore Workflows*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Automated Cyber Recovery**. These tools orchestrate multi-tier application recovery runbooks, validate clean recovery points against malware and ransomware corruption, automate failover into isolated clean-room environments, rebuild infrastructure via Infrastructure-as-Code (IaC), and verify Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) through non-disruptive recovery drills.



**Examples** include Cohesity Automated Workflows and Cyber Recovery Runbooks, Rubrik Security Cloud, Veeam Recovery Orchestrator, Commvault Metallic, Zerto, Druva, Dell Cyber Recovery, Cutover, Semperis, and Recovery Point (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated Kubernetes and cloud disaster recovery orchestration, declarative runbook execution, bare-metal/VM image restoration, and encrypted snapshot recovery — ideal for cyber resilience architects, SREs, backup engineers, and disaster recovery leads.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global automated cyber recovery and disaster recovery-as-a-service (DRaaS) market is estimated at **$15B–$20B+** in 2026–2027, driven by rising ransomware frequency, strict regulatory resilience mandates (such as DORA and NIS2), and enterprise cloud migration. The sector is **moderately concentrated** at the enterprise tier—dominated by a handful of large data-resilience platforms (Dell, Veeam, Cohesity, Rubrik, Commvault, HPE/Zerto)—while remaining **fragmented** across specialized niches such as identity forest recovery, runbook orchestration, and Kubernetes-native open-source tooling.

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Dell PowerProtect Cyber Recovery](https://dell.com)** | Automated cyber recovery vault and orchestration platform pairing an operational air gap with CyberSense AI corruption analytics and automated recovery runbooks. | Starts at ~$25,000+/yr (cloud/vault deployment, quote-based) | Interactive virtual labs (Dell Demo Center) & free cyber assessment | $95B+ rev (Dell Technologies) |
| **[Zerto (A Hewlett Packard Enterprise Company)](https://zerto.com)** | Continuous Data Protection (CDP) and disaster recovery platform offering journal-based point-in-time rewind to seconds before a ransomware attack with automated multi-VM orchestration. | Starts at ~$575–$750/VM/yr (base replication); ~$1,000+/VM/yr (Enterprise) | 14–15 day free trial (up to 15 VMs, full CDP & failover) | $30B+ rev (HPE) |
| **[Veeam Recovery Orchestrator](https://veeam.com)** | Automated disaster and cyber recovery orchestration engine offering one-click site failover, automated SureBackup clean-room malware verification, and dynamic compliance documentation. | Starts at ~$150–$250/workload/yr (Veeam Data Platform Premium) | 30-day free trial (full Data Platform Premium features) | $15B valuation / $1.7B+ ARR |
| **[Commvault Cloud & Metallic (Cleanroom Recovery)](https://commvault.com)** | Cloud-native cyber resilience suite delivering automated on-demand clean-room recovery, continuous cyber readiness testing, and orchestrated workload restoration across hybrid clouds. | Starts at ~$58/TB/mo (base SaaS); ~$1,500+/TB/yr (Cleanroom Recovery) | 30-day free trial (Commvault Cloud SaaS, no CC required) | ~$8B market cap / $1.18B rev |
| **[Cohesity Automated Workflows & Cyber Recovery Runbooks](https://cohesity.com)** | Enterprise cyber recovery orchestration platform providing automated runbooks, clean-room isolation (RecoveryAgent), threat intelligence snapshot scanning, and one-click multi-tier workload restoration. | Starts at ~$29,100/yr (10 BETB DataProtect as a Service) | 30-day free trial (DPaaS / Data Cloud) | ~$7B valuation / $1.5B+ ARR |
| **[Rubrik Security Cloud (Orchestrated Application Recovery)](https://rubrik.com)** | Zero-trust data security and cyber resilience platform featuring blueprint-driven recovery orchestration, preemptive clean recovery point identification, and isolated recovery environments. | Starts at ~$57,000/yr (avg. enterprise RSC contract) | Limited SaaS trial (M365/Google Workspace caps) & guided PoC | $1.32B rev / $1.46B+ ARR |
| **[Druva Data Resiliency Cloud](https://druva.com)** | 100% SaaS cyber recovery solution featuring curated ransomware recovery, automated clean snapshot identification, quarantined restore workflows, and cloud disaster recovery orchestration. | Starts at ~$8/user/mo (SaaS/endpoint); credit-based per TB/mo | 30-day free trial (cloud-native SaaS data protection) | $2B valuation / $200M+ ARR |
| **[Semperis (Active Directory Forest Recovery)](https://semperis.com)** | Automated identity cyber recovery platform reducing Active Directory forest restoration from days to minutes while stripping out hidden persistence backdoors. | Starts at ~$15,000+/yr (per-user / domain controller enterprise quote) | Free-forever community tools (Purple Knight & Forest Druid) | $1B valuation / $100M+ ARR |
| **[Cutover](https://cutover.com)** | Collaborative automated runbook and cyber recovery orchestration platform enabling enterprises to codify, rehearse, and execute complex multi-team IT and cyber incident recovery plans. | Starts at ~£59.99/governed user/mo (~$75/user/mo) | Limited execution-only user tier & AWS Resilience Funding Program | ~$20M–$28.5M est. rev |
| **[Recovery Point Systems (Resilience & DRaaS)](https://recoverypoint.com)** | Managed cyber resilience and Disaster Recovery as a Service (DRaaS) provider delivering isolated clean-room recovery environments, automated runbook testing, and hybrid failover. | Starts at ~$2,500+/mo (managed DRaaS, scoped by RTO/RPO) | Guided architecture demo & custom DRaaS PoC | ~$14.1M est. rev (acq. by CBTS) |



## Open-Source GitHub Projects



- **[Velero](https://github.com)**  

  CNCF open-source Kubernetes backup, migration, and disaster recovery orchestration tool automating cluster resource and persistent volume restoration across cloud providers.



- **[RamenDR](https://github.com)**  

  Kubernetes-native open-source disaster recovery orchestrator automating multi-cluster application failover, volume replication (Ceph/VolSync), and failback workflows.



- **[VolSync](https://github.com)**  

  Asynchronous open-source persistent volume replication operator for Kubernetes supporting Restic, Rclone, and Rsync movers for automated cross-cluster cyber recovery.



- **[OpenTofu](https://github.com)**  

  Open-source Infrastructure-as-Code (IaC) orchestration engine enabling deterministic, automated clean-room infrastructure provisioning and bare-metal/cloud rebuilding after a cyber incident.



- **[Ansible & AWX](https://github.com)**  

  Industry-standard open-source IT automation engine and web UI widely used to codify, schedule, and execute idempotent cyber recovery runbooks across servers, networks, and cloud APIs.



- **[Rundeck (Community Edition)](https://github.com)**  

  Open-source runbook automation and incident operations platform allowing teams to build self-service, auditable recovery workflows with RBAC and approval gates.



- **[StackStorm](https://github.com)**  

  Event-driven open-source automation platform ("IFTTT for Ops") that triggers automated isolation, snapshot validation, and multi-step recovery workflows from security alerts.



- **[Proxmox Backup Server](https://github.com)**  

  Enterprise open-source backup and recovery platform offering live-restore capabilities, remote datastore synchronization, client-side encryption, and automated verification jobs.



- **[Rear (Relax-and-Recover)](https://github.com)**  

  Leading open-source Linux disaster recovery and bare-metal system migration framework creating bootable rescue images to automatically partition, format, and restore servers.



- **[Clonezilla & DRBL](https://github.com)**  

  Open-source bare-metal disk imaging and multicast deployment suite enabling rapid mass-reimaging of compromised workstations and servers from known-good golden images.



- **[FOG Project](https://github.com)**  

  Open-source network computer cloning and management platform automating PXE-boot OS re-imaging and endpoint recovery at scale following ransomware outbreaks.



- **[Restic](https://github.com)**  

  Fast, end-to-end encrypted, deduplicating open-source backup and restore CLI supporting point-in-time snapshot mounting (`restic mount`) for clean-room forensic inspection before recovery.



- **[Kopia](https://github.com)**  

  Cross-platform open-source snapshot and recovery tool offering policy-driven retention, encrypted S3/GCS repositories, and instant snapshot mounting for rapid file and volume restoration.



- **[Barman & pgBackRest](https://github.com)**  

  Battle-tested open-source PostgreSQL disaster recovery engines automating Point-In-Time Recovery (PITR) to the exact second prior to data corruption or ransomware encryption.



- **[OpenZFS & Syncoid](https://github.com)**  

  Open-source copy-on-write storage and snapshot orchestration toolset enabling instant sub-second rollback (`zfs rollback`) and automated cross-site failover replication.



- **[Temporal](https://github.com)**  

  Open-source durable execution workflow engine ideal for building fault-tolerant, stateful cyber recovery orchestrators that survive transient infrastructure failures mid-recovery.



### Additional Strong Open-Source Options



- **[Shovel / Shuffle SOAR](https://github.com)** for visual security orchestration connecting SIEM/EDR containment alerts directly to automated recovery playbooks.

- **[ClamAV & YARA](https://github.com)** for automated pre-recovery malware and IOC scanning of mounted backup snapshots inside clean-room staging zones.

- **[Samba AD / FreeIPA Backup & Restore](https://github.com)** for open-source identity infrastructure replication and scripted domain recovery workflows.

- **[Packer (HashiCorp)](https://github.com)** for building hardened, immutable golden machine and container images ready for rapid clean-room redeployment.

- **[k8up](https://github.com)** for a Kubernetes backup operator built on Restic automating pre-backup application hooks and S3 restoration.



**Frameworks for building custom systems**: Combine **OpenTofu + Ansible AWX / Rundeck** (automated clean-room IaC & recovery runbooks) with **Velero / Proxmox Backup Server / Restic** (immutable workload & cluster recovery), **ClamAV + YARA** (automated clean recovery point scanning), and **OpenZFS / pgBackRest** (instant point-in-time rollback) for an end-to-end open-source cyber recovery platform.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

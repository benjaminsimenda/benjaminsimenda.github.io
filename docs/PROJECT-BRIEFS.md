# Technical Portfolio Project Briefs

These are the six project scopes selected for Benjamin Simenda's portfolio. They are implementation briefs, not claims that every build is already complete. Mark a project **Completed** only after source code, configuration and reproducible test evidence are published.

## 1. Two-Site Corporate Network with Inter-VLAN Security
**Discipline:** Network engineering · **Lab:** Cisco Packet Tracer

Connect Headquarters (Site A) and a Remote Branch Office (Site B) over a point-to-point link using OSPF. Configure three isolated VLANs per site, Layer 3 inter-VLAN routing, ACL-based traffic controls, SSH administration and disable Telnet.

**Evidence:** topology diagram, addressing/VLAN table, OSPF neighbour and route output, permitted/denied ACL tests, SSH validation.

## 2. Cloud Threat Detection Pipeline & Incident Triage
**Discipline:** Security operations · **Tools:** Linux VM, Wazuh, agent, Sysmon, Atomic Red Team, MITRE ATT&CK

Collect endpoint telemetry, generate controlled test events with Atomic Red Team, investigate Wazuh alerts, map detections to MITRE ATT&CK and produce an incident triage report with containment recommendations.

**Evidence:** architecture, sanitized alert screenshots, test-to-technique mapping, incident timeline and triage report.

## 3. Multi-Region Hybrid Cloud Infrastructure & Identity Governance
**Discipline:** Cloud security · **Platform:** Azure

Configure Microsoft Entra ID, RBAC and Conditional Access; build two peered VNets; deploy a private VM; apply NSGs; use Azure Bastion and Key Vault.

**Evidence:** architecture, role/permission matrix, sanitized network rules, access-control tests and Key Vault validation.

## 4. High-Availability 3-Tier Web Architecture with Auto-Scaling
**Discipline:** Cloud architecture · **Platform:** AWS

Build an AWS VPC across two Availability Zones with an Application Load Balancer, private EC2 Auto Scaling instances running NGINX and a private RDS database. Test health checks and automatic instance replacement.

**Evidence:** architecture, subnet/route design, security-group matrix, load-balancer health checks, scaling activity and recovery test results.

## 5. Automated Infrastructure-as-Code Deployment Pipeline
**Discipline:** DevSecOps · **Tools:** Terraform, S3, DynamoDB, GitHub Actions

Create reusable Terraform modules, S3 remote state and DynamoDB state locking. Run Terraform formatting, validation and plan checks in GitHub Actions. Protect credentials with scoped permissions.

**Evidence:** module structure, sanitized backend configuration, workflow YAML, CI logs and a deliberate validation-failure test.

## 6. Bare-Metal Multi-Node Cluster & Live Break-Fix Runbook
**Discipline:** Platform engineering · **Tools:** Linux, kubeadm, Kubernetes, NGINX Ingress

Provision three Linux VMs, bootstrap a kubeadm cluster, configure NGINX Ingress, persistent storage and network policies. Exercise API-server, kubelet and certificate-related failure scenarios in a controlled lab.

**Evidence:** topology, node/workload status, ingress/storage/network-policy tests and a runbook with symptoms, diagnostics, remediation and recovery checks.

## Publication checklist
- [ ] Dedicated source repository or clearly identified project directory
- [ ] README with objective, architecture, prerequisites and setup steps
- [ ] Architecture/topology diagram
- [ ] Sanitized configuration (no credentials, tokens, private keys or personal data)
- [ ] Reproducible validation steps and actual test output
- [ ] Screenshots or short demo
- [ ] Limitations, lessons learned and next steps
- [ ] Accurate status: Planned, In progress or Completed

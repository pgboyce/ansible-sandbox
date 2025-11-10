# Lab 4 – Ansible Automation Lab
## Automating Local Redis Installation and Configuration
### Overview
This lab demonstrates the fundamentals of **Ansible**, an agent-less configuration-management and automation framework used 
across private-cloud and enterprise environments.

The goal is to **automate the setup of Redis** on a local Ubuntu VM using an Ansible playbook — installing the package, enabling the service, verifying connectivity, and illustrating repeatable, no-change 
behavior once the target state is achieved.

---

## ⚙Why This Matters
Modern ServerOS and Private-Cloud environments rely on tools like **Ansible**, **Terraform**, and **Jenkins** to ensure consistent configuration across thousands of hosts.

Understanding how Ansible enforces system state connects directly to: 
- automated patching & compliance,
- infrastructure-as-code principles, 
- reduced human error during environment provisioning. 

## Architecture
```text
Ubuntu VM (AWS Lightsail / EC2) │ ├── Ansible Controller (local host) │ ├── inventory.ini ← defines target hosts 
(127.0.0.1) │ ├── redis_setup.yml ← Ansible playbook │ └── /etc/redis ← managed configuration │
└── Redis Service installed via Ansible

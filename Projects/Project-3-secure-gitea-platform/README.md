# Project 3: Secure Self-Hosted Gitea Collaboration Platform

## Project Overview
This project deploys a private Gitea collaboration service on a single AWS EC2 instance using Terraform, Ansible, Docker Compose, Nginx HTTPS reverse proxy, UFW host firewall, and automated S3 backups.

## Repository Structure
- `terraform/modules/network/` — VPC, public subnet, Internet Gateway, route table, and least-privilege security groups for SSH and HTTPS.
- `terraform/modules/compute/` — Tagged EC2 compute instance and associated IAM/access configuration for S3 backups.
- `terraform/modules/backup_bucket/` — Private encrypted S3 backup bucket with public access blocked.
- `ansible/roles/docker/` — Installs Docker Engine and Docker Compose plugin on the EC2 host.
- `ansible/roles/gitea/` — Deploys the Gitea Docker Compose stack with persistent storage and service-specific handlers.
- `ansible/roles/nginx_tls/` — Generates a self-signed TLS certificate, configures Nginx HTTPS reverse proxy with HTTP-to-HTTPS redirect, and enforces UFW rules.
- `ansible/roles/backup/` — Installs backup/restore scripts, configures logging, and schedules automated cron backups.
- `compose/` — Docker Compose template and configuration files for Gitea.
- `scripts/` — Bash scripts (`backup-gitea.sh` and `restore-gitea.sh`) for S3 backup and validated restoration.
- `screenshots/` — Verification screenshots captured across Parts 1 to 5.
- `docs/` — Architecture diagrams and supporting technical documentation.
- `report/` — Final formatted PDF report (`Project3_<YourName>_<YourRollNumber>.pdf`).

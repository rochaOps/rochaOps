# Luis Rocha

**Cloud Infrastructure Engineer** · AWS · Terraform · Ansible · Kubernetes · GitHub Actions
Based in Japan · open to remote and relocation

I spent about six years as the sole systems administrator for a healthcare group and delivered two freelance AWS projects. Today I lead a manufacturing team in Japan and build cloud and on-premises infrastructure with Terraform and Ansible. My earlier work in industrial automation also shapes how I approach troubleshooting.

[Read my résumé](https://rochaluis.com/boring_resume.html) · [Explore my Proxmox deployment pipeline](https://github.com/rochaOps/proxmox-iac-pipeline)

## Featured projects

| Project | What it shows |
|---|---|
| [**proxmox-iac-pipeline**](https://github.com/rochaOps/proxmox-iac-pipeline) | GitOps for an on-premises Proxmox lab: Terraform provisions the VMs, Ansible configures them, and GitHub Actions plans on every pull request and applies on merge. AWS OIDC and S3 remote state, no static keys. |
| [**cloudcontent-infrastructure**](https://github.com/rochaOps/cloudcontent-infrastructure) | Terraform for CloudContent, a content platform on AWS: remote state bootstrap, GitHub OIDC with separate plan and apply roles, and private EC2 labs managed through SSM with ECR, Docker and Ansible, without public IPs, SSH or bastion hosts. |
| [**cloudcontent-governance**](https://github.com/rochaOps/cloudcontent-governance) | AWS Organizations, IAM Identity Center and SCP guardrails in Terraform, including region and instance-type limits for the sandbox OU. |
| [**rochaos**](https://github.com/rochaOps/rochaos) | My portfolio at [rochaluis.com](https://rochaluis.com): a terminal-style site in vanilla HTML, CSS and JavaScript, self-hosted on nginx in my homelab. |

## Certifications

- AWS Certified Solutions Architect – Associate (SAA-C03), 2026
- HashiCorp Certified: Terraform Associate, 2026
- Certified Kubernetes Administrator (CKA): in progress, exam planned for January 2027

## Toolbox

- **Cloud:** AWS (VPC, EC2, ECR, RDS, S3, IAM, STS, SSM, Organizations, IAM Identity Center)
- **IaC and configuration:** Terraform, Ansible, cloud-init
- **CI/CD:** GitHub Actions (OIDC, self-hosted runners), TFLint, ansible-lint
- **Containers:** Docker, Kubernetes
- **Platform and network:** Linux (Debian), Proxmox VE, OPNsense, VLANs
- **Observability:** Prometheus, Grafana

## Currently

- Preparing for the CKA with hands-on labs.
- Adding Kubernetes nodes to the homelab, provisioned by the same pipeline.
- Moving the CloudContent workload from EC2 and Docker to Kubernetes with Argo CD, followed by Prometheus/Grafana and FinOps.

## Contact

- Portfolio: [rochaluis.com](https://rochaluis.com)
- LinkedIn: [linkedin.com/in/rocha-luis](https://www.linkedin.com/in/rocha-luis)
- Email: [luis@rochaluis.com](mailto:luis@rochaluis.com)

## Operations note — restoring observability

After a home-server recovery, the Grafana database backup brought back the dashboards and data sources. Prometheus scrape configuration, Loki configuration and the log shipper configuration had to be reconstructed. Restoring the dashboard layout and restoring the data path were separate milestones. My recovery drill checks both dashboard identity and a successful query against a test data source. A timed drill is pending.

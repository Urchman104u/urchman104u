# Hi, I'm Uchechukwu 👋

**Cloud & DevOps Engineer** · Azure · Kubernetes · IaC · CI/CD

I build cloud infrastructure that is **repeatable, secure by default and cheap to run**: everything as code, tested before it touches a real subscription, and deployed through pipelines rather than portal clicks.

- 🔭 Currently building: hands-on Azure IaC and pipeline projects (see the pinned repos below)
- 💼 Open to: Cloud / DevOps / Platform Engineering roles
- 📍 Based in Lagos, Nigeria · open to remote, hybrid or relocation
- 📫 Reach me: [LinkedIn](https://linkedin.com/in/uchechukwu-ogubunka) · ahaiweuche@gmail.com

---

### 🛠️ Tech stack

**Cloud & containers**
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(AKS)-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat&logo=argo&logoColor=white)

**Infrastructure as Code & config management**
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)

**CI/CD & DevSecOps**
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat&logo=azuredevops&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat&logo=aqua&logoColor=white)
![cosign](https://img.shields.io/badge/cosign-image_signing-4051B5?style=flat&logo=sigstore&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-IaC_scanning-4B32C3?style=flat)
![TFLint](https://img.shields.io/badge/TFLint-linting-5C4EE5?style=flat)

**Scripting & OS**
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Tools**
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)

---

### 📌 Featured projects

| Project | What it shows |
|---|---|
| [**aks-gitops-platform**](https://github.com/Urchman104u/aks-gitops-platform) | Production-style AKS platform: Terraform (private API, workload identity, bring-your-own kubelet identity) + Argo CD app-of-apps GitOps, Gateway API, Kyverno policies, cert-manager. 14 offline `terraform test` runs, least-privilege RBAC for delivery pipelines. |
| [**orders-api**](https://github.com/Urchman104u/orders-api) | End-to-end sample service that ties it together: zero-dependency Node.js API with 100% line coverage, distroless non-root image, Kustomize base, and an Azure Pipeline built on my templates that scans, signs and promotes by digest onto the AKS platform. |
| [**azure-pipelines-templates**](https://github.com/Urchman104u/azure-pipelines-templates) | Reusable Azure DevOps YAML templates: Java/.NET/Node builds, Trivy scan gate, cosign signing with a Key Vault key, digest-pinned GitOps promotion to AKS via Argo CD, and IIS deploys with automatic rollback. Statically validated and linted in CI. |
| [**azure-private-windows-vm-iac**](https://github.com/Urchman104u/azure-private-windows-vm-iac) | Private Windows Server 2022 VM on Azure with Terraform + Ansible (Java 21). No public IP, NSG-restricted access, Trusted Launch, 12 offline `terraform test` cases, TFLint + Checkov scanning, keyless OIDC plan pipeline. |

---

### 🧭 How I work

- **Safe by default:** private networking, least-privilege access, no secrets in code.
- **Tested before deployed:** linting, security scanning and unit tests run on every pull request.
- **Supply-chain aware:** images scanned, signed and deployed by digest, never by mutable tag.
- **Cost-aware:** auto-shutdown, right-sized SKUs and `terraform destroy` when the lab is done.
- **Documented:** every repo has an architecture diagram, a quick start and the design trade-offs.

---

### 📈 GitHub activity

![GitHub stats](https://github-readme-stats.vercel.app/api?username=Urchman104u&show_icons=true&hide_border=true)

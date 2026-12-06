
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07111F,50:123B5D,100:00C2FF&height=230&section=header&text=CHETAN%20SAMRA&fontSize=58&fontColor=FFFFFF&fontAlignY=38&desc=AZURE%20CLOUD%20%7C%20DEVOPS%20%7C%20DEVSECOPS&descSize=19&descAlignY=60&animation=fadeIn&font=Outfit" width="100%" alt="Chetan Samra - Azure Cloud and DevSecOps"/>

<br/>

<a href="https://github.com/SamraChetan">
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3000&pause=900&color=00C2FF&center=true&vCenter=true&width=850&lines=Azure+Cloud+%26+DevOps+Engineer;Infrastructure+as+Code+%7C+Terraform+%7C+CI%2FCD;DevSecOps+%7C+Cloud+Security+%7C+Automation;Building+Secure%2C+Scalable+Cloud+Infrastructure" alt="Professional Introduction"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/IT_Experience-13%2B_Years-123B5D?style=for-the-badge" />
<img src="https://img.shields.io/badge/Cloud_%26_DevOps-5%2B_Years-087E8B?style=for-the-badge" />
<img src="https://img.shields.io/badge/Primary_Cloud-Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>

<br/><br/>

<a href="mailto:samra8jan@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/chetansamra/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="https://github.com/SamraChetan">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=SamraChetan&style=flat-square&color=00C2FF&label=PROFILE+VIEWS" />

</div>

---

## 👨‍💻 About Me

**Azure Cloud & DevOps Engineer | DevSecOps | Infrastructure Automation**

I am an IT professional with **13+ years of overall experience**, including **5+ years of hands-on experience in Cloud Engineering and DevOps**.

My professional journey spans IT Service Management, Data Center Operations, Azure Cloud Infrastructure, and DevOps Engineering.

I specialize in building and automating secure, scalable, and reliable cloud infrastructure using Microsoft Azure, Terraform, Azure DevOps, and modern DevSecOps practices.

My focus is on bridging traditional infrastructure operations with cloud-native engineering through Infrastructure as Code, CI/CD automation, security governance, and operational excellence.

### What I Work On

- ☁️ **Azure Cloud Architecture:** Virtual Networks, Landing Zones, Hub-Spoke, Multi-Environment Infrastructure.
- ⚙️ **Infrastructure as Code:** Terraform, reusable modules, remote state, infrastructure provisioning and drift detection.
- 🚀 **CI/CD Engineering:** Azure DevOps Pipelines, GitHub Actions, Jenkins and deployment automation.
- 🛡️ **DevSecOps:** Security scanning, policy enforcement, secret management and infrastructure compliance.
- 🐳 **Containerization:** Docker, Kubernetes and Azure Kubernetes Service (AKS).
- 🌐 **Cloud Networking:** Application Gateway, WAF, Azure Firewall, Private Endpoints, VPN and Bastion.
- 📊 **Monitoring & SRE:** Azure Monitor, Log Analytics, alerting, reliability and incident management.
- 💰 **FinOps & Governance:** Resource optimization, cost monitoring, Azure Policy and infrastructure governance.

---

## 🏆 Featured Projects

A selection of my Azure Cloud, DevOps and Infrastructure Automation portfolio projects.

<table width="100%">
<tr>
<td width="50%" valign="top">

### 🏛️ Azure Multi-Region Landing Zone

<a href="https://github.com/SamraChetan/azure-multi-region-landing-zone">
<img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
</a>

Enterprise-style Azure Landing Zone reference architecture using Terraform.

**Key Components**
- Hub-Spoke Network Architecture
- Multi-Region Infrastructure Design
- Application Gateway WAF
- Azure Firewall and Bastion
- Key Vault and Private Endpoints
- Network Security Groups

`Azure` `Terraform` `Networking`

</td>
<td width="50%" valign="top">

### ⚙️ Azure DevSecOps IaC Pipelines

<a href="https://github.com/SamraChetan/azure-devsecops-iac-pipelines">
<img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
</a>

Reusable CI/CD pipeline patterns for secure Terraform deployments.

**Key Components**
- Multi-Stage Azure DevOps YAML
- Terraform Validation and Planning
- Checkov and TFLint
- Infracost Integration
- Approval-Based Deployment
- Terraform Drift Detection

`Azure DevOps` `Terraform` `DevSecOps`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗺️ Azure Migration Blueprint

<a href="https://github.com/SamraChetan/azure-multi-region-migration-blueprint">
<img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
</a>

Structured enterprise cloud migration planning framework.

**Key Components**
- Migration Assessment
- Architecture Decision Matrix
- Wave-Based Migration Strategy
- Cutover and Rollback Runbooks
- PowerShell Validation
- Post-Migration Checklist

`Azure Migration` `PowerShell` `Architecture`

</td>
<td width="50%" valign="top">

### 💰 Azure FinOps Governance Automation

<a href="https://github.com/SamraChetan/azure-finops-governance-automation">
<img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
</a>

Automation patterns for Azure resource governance and cost optimization.

**Key Components**
- Unused Resource Identification
- Public IP Auditing
- VM Right-Sizing Analysis
- Azure Policy Governance
- Automated Reporting
- PowerShell and Python Runbooks

`FinOps` `Azure Policy` `Automation`

</td>
</tr>
</table>

---

## 🏗️ Cloud Architecture & Engineering

My architecture portfolio focuses on enterprise cloud design principles, security boundaries, network segmentation, and infrastructure automation.

### Azure Landing Zone – Reference Architecture

```mermaid
flowchart TB
    U["Global Users"] --> AFD["Azure Front Door"]

    AFD --> WAF1["Application Gateway WAF - India"]
    AFD --> WAF2["Application Gateway WAF - USA"]

    subgraph HUB["Hub Network - Connectivity & Security"]
        FW["Azure Firewall"]
        BAS["Azure Bastion"]
        VPN["VPN Gateway"]
        KV["Key Vault"]
    end

    subgraph SPOKE["Spoke Network - Workload Infrastructure"]
        FE["Frontend Subnet"]
        ILB["Internal Load Balancer"]
        BE["Backend Subnet"]
        DB["Database Subnet"]
    end

    WAF1 --> FE
    WAF2 --> FE
    FE --> ILB
    ILB --> BE
    BE --> DB

    SPOKE --> FW
    BAS --> SPOKE
    VPN --> HUB
    KV --> SPOKE
```

### Architecture Principles

| Domain | Design Approach |
|---|---|
| Global Traffic | Azure Front Door and regional ingress |
| Network | Hub-Spoke and segmented VNets |
| Workloads | Frontend, Backend and Database tiers |
| Security | NSGs, Azure Firewall and WAF |
| Administration | Azure Bastion and private access |
| Secrets | Azure Key Vault |
| IaC | Modular Terraform |
| Governance | Azure Policy and RBAC |
| Monitoring | Azure Monitor and Log Analytics |
| Resilience | Backup, recovery and regional planning |

---

## 🛠️ Technical Skills & Technology Stack

### Cloud & Infrastructure

<p>
<img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Azure_Virtual_Network-0078D4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Azure_Landing_Zones-005A9E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Hybrid_Cloud-334155?style=for-the-badge"/>
</p>

### Infrastructure as Code & Automation

<p>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white"/>
<img src="https://img.shields.io/badge/Bicep-0078D4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
</p>

### DevOps & CI/CD

<p>
<img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
<img src="https://img.shields.io/badge/Git- F05032?style=for-the-badge&logo=git&logoColor=white"/>
</p>

### Containers & Orchestration

<p>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/AKS-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white"/>
</p>

### Security & Compliance

<p>
<img src="https://img.shields.io/badge/Checkov-5B3FD1?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TFLint-7B42BC?style=for-the-badge"/>
<img src="https://img.shields.io/badge/tfsec-334155?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Gitleaks-DC2626?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white"/>
<img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Azure_Key_Vault-005A9E?style=for-the-badge"/>
</p>

### Networking & Security Infrastructure

<p>
<img src="https://img.shields.io/badge/Azure_Firewall-EA580C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Application_Gateway-0078D4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Private_Endpoint-15803D?style=for-the-badge"/>
<img src="https://img.shields.io/badge/NSG-2563EB?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Azure_Bastion-005A9E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/VPN_Gateway-0284C7?style=for-the-badge"/>
</p>

### Monitoring, SRE & FinOps

<p>
<img src="https://img.shields.io/badge/Azure_Monitor-0078D4?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Log_Analytics-0369A1?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Application_Insights-D97706?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Infracost-0D9488?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Azure_Policy-2563EB?style=for-the-badge"/>
</p>

### Systems & IT Operations

<p>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/ServiceNow-62D84E?style=for-the-badge&logo=servicenow&logoColor=white"/>
<img src="https://img.shields.io/badge/ITIL-334155?style=for-the-badge"/>
</p>

---

## 🎯 Currently Exploring

- Advanced Azure Landing Zone Architecture
- Terraform Enterprise Modules and Policy-as-Code
- AKS Administration and Kubernetes Networking
- GitOps with ArgoCD and Flux
- DevSecOps Pipeline Security and Supply Chain Protection
- Azure Observability and SRE Practices
- FinOps Automation and Cloud Cost Optimization

---

## 📊 GitHub Analytics

<div align="center">

<img src="https://github-profile-trophy.vercel.app/?username=SamraChetan&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" width="100%" alt="GitHub Trophies"/>

<br/><br/>

<img height="170" src="https://github-readme-stats.vercel.app/api?username=SamraChetan&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00C2FF&icon_color=00C2FF&include_all_commits=true" alt="GitHub Statistics"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=SamraChetan&theme=tokyonight&hide_border=true&background=0D1117&ring=00C2FF&fire=A78BFA&currStreakLabel=00C2FF" alt="GitHub Streak"/>

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=SamraChetan&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00C2FF" alt="Top Languages"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=SamraChetan&theme=tokyo-night&bg_color=0D1117&color=00C2FF&line=A78BFA&point=FFFFFF&hide_border=true" width="100%" alt="Contribution Activity"/>

<br/><br/>

<img src="https://raw.githubusercontent.com/SamraChetan/SamraChetan/output/github-contribution-grid-snake.svg" width="100%" alt="Contribution Snake Animation"/>

</div>

---

## 🤝 Let's Connect

I am passionate about cloud engineering, infrastructure automation, DevSecOps, and solving complex infrastructure challenges.

Always interested in sharing knowledge, collaborating on engineering projects, and discussing modern cloud architecture.

<div align="center">

### Automate Infrastructure. Secure Workloads. Engineer Reliability.

<br/>

<a href="https://github.com/SamraChetan">
<img src="https://img.shields.io/badge/GitHub-SamraChetan-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/chetansamra/">
<img src="https://img.shields.io/badge/LinkedIn-Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:samra8jan@gmail.com">
<img src="https://img.shields.io/badge/Email-Get_in_Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07111F,50:123B5D,100:00C2FF&height=110&section=footer" width="100%" alt="Footer"/>

</div>

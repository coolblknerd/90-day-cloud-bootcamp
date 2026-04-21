# Cloud Engineering Breakin Playbook

## 12-Week Self-Paced Program | Beginner to Job-Ready

---

## Who This Is For

You have touched code before. You've run a few commands in a terminal. Maybe you've spun up a VPS or followed a tutorial. But you don't yet have the coherent, demonstrable skill set that gets you hired as a cloud engineer.

This playbook closes that gap — not by loading you with theory, but by building three real projects that compound on each other, ending with a portfolio that shows employers you can ship and operate real infrastructure.

**What you will be able to do at the end:**

- Deploy and operate cloud infrastructure using code
- Administer Linux systems confidently
- Build production-style application stacks with containers, reverse proxies, and monitoring
- Explain every decision you made and why

---

## Program Structure

| Phase | Weeks | Focus |
| ----- | ----- | ----- |
| Phase 1: Foundations | 1–4 | Linux, networking, scripting, local environment |
| Phase 2: Cloud Infrastructure | 5–8 | AWS, Terraform, IaC, VPC design |
| Phase 3: Production Systems | 9–12 | Docker, NGINX, Prometheus, Grafana, portfolio |

**Time commitment:** 10–15 hours/week. More is better, but consistency beats intensity.

**Tools you'll need:**

- A laptop (Mac, Linux, or Windows with WSL2)
- An AWS account (free tier covers most of this; budget ~$10–20 total)
- A GitHub account
- A domain name (~$12/year from Namecheap or Porkbun — optional but recommended)

---

## Phase 1: Foundations (Weeks 1–4)

### Project 1: Local Multi-Node Lab with Vagrant

**The idea:** Before touching the cloud, you need to be comfortable with the environment the cloud runs on — Linux. You'll build a local multi-node lab using Vagrant and VirtualBox, simulating a real multi-server environment on your own machine.

**Why this matters:** Every cloud resource is ultimately a Linux machine. Cloud engineers who can't administer Linux are dependent on GUIs and wizards. This project makes you dangerous in a shell.

---

### Week 1: Linux Fundamentals + Lab Setup

**Objectives:**

- Install Vagrant and VirtualBox
- Provision your first VM via a `Vagrantfile`
- Navigate the Linux filesystem with confidence
- Manage users, groups, and permissions

**Daily practice (30–60 min each):**

```text
Day 1: Install Vagrant + VirtualBox. Boot an Ubuntu 22.04 VM. SSH in.
Day 2: Filesystem navigation — ls, cd, find, tree, pwd, absolute vs relative paths
Day 3: File operations — cp, mv, rm, mkdir, touch, cat, less, head, tail
Day 4: Users and permissions — useradd, passwd, chmod, chown, groups, sudo
Day 5: Text processing — grep, awk, sed, cut, sort, uniq, wc
Day 6-7: Build your first multi-VM Vagrantfile (control node + 2 worker nodes)
```

**Checkpoint:** You can SSH into any node, create a user, set permissions, and find any file without Googling the syntax.

**Deliverable:** A `Vagrantfile` that provisions 3 VMs (1 control + 2 workers) with static IPs, shared folders, and a provisioning script that installs common tools on boot.

---

### Week 2: Networking + Shell Scripting

**Objectives:**

- Understand TCP/IP, subnets, and ports (the way an engineer does, not just a student)
- Write useful Bash scripts
- Configure inter-VM networking

**Daily practice:**

```text
Day 1: Networking concepts — IP, CIDR, subnets, gateways, DNS, NAT
Day 2: Network tools — ip addr, netstat, ss, ping, traceroute, curl, nmap
Day 3: Configure your VMs to talk to each other. Verify with ping + curl.
Day 4: Bash scripting basics — variables, conditionals, loops, functions
Day 5: Write a provisioning script that sets up a new user, installs packages,
        and configures SSH keys automatically
Day 6-7: Build a system health script that reports CPU, memory, disk, and
          network stats. Output to a log file with timestamps.
```

**Checkpoint:** You can explain what `192.168.56.0/24` means, why you'd use port 22 vs 80, and write a Bash script without looking up basic syntax.

**Deliverable:** `scripts/provision.sh` and `scripts/health-check.sh` — both documented, both committed to GitHub.

---

### Week 3: Process Management, Services, and Logging

**Objectives:**

- Manage services with systemd
- Understand and configure logging (journald, syslog)
- Set up a basic NGINX web server across your lab

**Daily practice:**

```text
Day 1: systemd — systemctl, journalctl, service states, unit files
Day 2: Install NGINX on worker nodes. Serve a custom HTML page on each.
Day 3: Write a custom systemd unit file for a simple Python HTTP server
Day 4: Centralized logging concepts — forward logs from workers to control node
Day 5: cron jobs — schedule your health-check script to run every 5 minutes
Day 6-7: SSH hardening — disable root login, enforce key-based auth,
          change default port, configure fail2ban
```

**Checkpoint:** You can start/stop/enable services, read logs, and explain what `/var/log/syslog` contains and why it matters.

**Deliverable:** A working NGINX setup on both worker nodes, custom systemd service, SSH hardening applied and documented.

---

### Week 4: Automation, Documentation, and Project Wrap-Up

**Objectives:**

- Automate full environment setup from a single command
- Write architecture documentation
- Draw a network diagram of your lab

**Daily practice:**

```text
Day 1: Refactor all provisioning into idempotent scripts (safe to re-run)
Day 2: Create a Makefile with targets: up, down, status, provision, clean
Day 3: Draw your network diagram (use draw.io or Excalidraw — free)
Day 4: Write your project README (see template below)
Day 5: Record a 3-minute walkthrough video (Loom is free)
Day 6-7: Final polish — clean up commit history, tag v1.0.0, push to GitHub
```

**Checkpoint:** A stranger can clone your repo, run `make up`, and have a working 3-node lab in under 5 minutes.

**Project 1 Deliverable:** Complete GitHub repo with Vagrantfile, provisioning scripts, health check scripts, Makefile, architecture diagram, and README. Tagged `v1.0.0`.

---

## Phase 2: Cloud Infrastructure (Weeks 5–8)

### Project 2: AWS Infrastructure with Terraform

**The idea:** You'll take what you learned about networking and Linux and deploy it to AWS using Terraform — the industry standard for Infrastructure as Code. By the end, you'll have a production-style VPC with public and private subnets, EC2 instances, security groups, and an application load balancer, all defined in code.

**Why this matters:** The ability to write Terraform is one of the most direct paths to a cloud engineering job. Infrastructure as Code is not optional in modern cloud shops.

---

### Week 5: AWS Core Concepts + Terraform Basics

**Objectives:**

- Navigate the AWS console for EC2, VPC, IAM, and S3
- Understand the AWS shared responsibility model
- Write basic Terraform to provision resources

**Daily practice:**

```text
Day 1: AWS account setup — MFA, billing alerts, IAM user (never use root)
Day 2: VPC deep dive — subnets, route tables, internet gateways, NAT gateways
Day 3: EC2 — instance types, AMIs, key pairs, security groups, user data
Day 4: Install Terraform. Run your first `terraform init / plan / apply`
Day 5: Provision an EC2 instance with Terraform. SSH in. Destroy it.
Day 6-7: Provision a VPC with one public subnet, an internet gateway,
          and an EC2 instance using Terraform
```

**Checkpoint:** You can explain the difference between a public and private subnet, and provision/destroy AWS infrastructure without touching the console.

**Deliverable:** `main.tf` that provisions a basic VPC + EC2. Committed, but marked as learning stage.

---

### Week 6: Production VPC Design

**Objectives:**

- Design a multi-tier VPC architecture (public + private subnets across AZs)
- Implement security groups with least-privilege rules
- Store Terraform state remotely in S3

**Daily practice:**

```text
Day 1: Multi-AZ VPC — 2 public + 2 private subnets across us-east-1a and 1b
Day 2: Security groups — web tier (80/443 public), app tier (8080 from web only),
        bastion (22 from your IP only)
Day 3: NAT Gateway — allow private instances to reach the internet outbound
Day 4: Remote state — S3 bucket + DynamoDB table for state locking
Day 5: Terraform variables and outputs — parameterize everything
Day 6-7: Modules — refactor your VPC and EC2 into reusable Terraform modules
```

**Architecture you're building:**

```text
Internet
    |
[Internet Gateway]
    |
[Public Subnet A]  [Public Subnet B]
  [Bastion]        [Load Balancer]
    |
[Private Subnet A] [Private Subnet B]
  [App Server]     [App Server]
    |
[NAT Gateway]
```

**Checkpoint:** Your entire architecture can be destroyed and recreated in under 10 minutes with `terraform apply`. State is stored remotely.

**Deliverable:** Modular Terraform codebase with VPC, EC2, security groups, and S3 remote state. Clean variable file. No hardcoded values except in `terraform.tfvars`.

---

### Week 7: IAM, S3, and Application Load Balancer

**Objectives:**

- Write IAM policies with least privilege
- Use S3 for application assets and logs
- Configure an Application Load Balancer with target groups

**Daily practice:**

```text
Day 1: IAM — roles, policies, instance profiles (EC2 accessing S3 via IAM role)
Day 2: S3 — buckets, versioning, lifecycle policies, bucket policies
Day 3: EC2 user data — bootstrap a web server at launch via cloud-init
Day 4: Application Load Balancer — target groups, health checks, listeners
Day 5: HTTPS — ACM certificate + ALB HTTPS listener (if you have a domain)
Day 6-7: Wire everything together: ALB → private EC2 instances behind NAT
```

**Checkpoint:** Traffic flows: browser → ALB (port 443) → EC2 in private subnet. EC2 can reach S3 via IAM role, never using access keys.

**Deliverable:** Full ALB setup in Terraform with health checks, HTTPS (if domain available), and an IAM role for EC2.

---

### Week 8: Cost Management, Tagging, and Project Wrap-Up

**Objectives:**

- Apply consistent tagging for cost allocation
- Set up billing alerts and budgets
- Write the architecture documentation

**Daily practice:**

```text
Day 1: Tagging strategy — Environment, Project, Owner on every resource
Day 2: AWS Cost Explorer + Budgets — set a $25/month alert
Day 3: Review and refactor Terraform — add tagging, fix hardcoded values
Day 4: Architecture diagram — draw your full AWS architecture
Day 5: Write the project README (architecture, decisions, cost estimate)
Day 6-7: Final polish — terraform fmt, tflint, tag v1.0.0
```

**Checkpoint:** Someone can read your README and understand the architecture, why you made the decisions you did, and what it costs to run.

**Project 2 Deliverable:** Complete Terraform codebase (modular), architecture diagram, README with cost breakdown and design decisions. Tagged `v1.0.0`.

---

## Phase 3: Production Systems (Weeks 9–12)

### Project 3: Containerized App with NGINX, Prometheus, and Grafana

**The idea:** You'll deploy a real application (a simple web app) using Docker, serve it through NGINX as a reverse proxy, and monitor it with Prometheus and Grafana — all deployed on your AWS EC2 infrastructure from Phase 2. This is the stack that runs most of the internet.

**Why this matters:** Containers, reverse proxies, and monitoring are table stakes for cloud engineering. This project ties everything together.

---

### Week 9: Docker Fundamentals

**Objectives:**

- Build and run Docker containers
- Understand images, layers, volumes, and networks
- Write production-quality Dockerfiles

**Daily practice:**

```text
Day 1: Docker concepts — images, containers, registries, layers
Day 2: Run your first containers — nginx, postgres, python app
Day 3: Write a Dockerfile for a simple Python Flask or Node.js app
Day 4: Docker volumes and networking — bridge, host, named volumes
Day 5: Multi-stage builds — reduce image size for production
Day 6-7: Push your image to Docker Hub or AWS ECR
```

**The app:** A simple "status dashboard" web app that displays server metrics. It doesn't need to be fancy — it needs to be real and deployed.

**Checkpoint:** You can write a Dockerfile from scratch, build an image, run it, and push it to a registry. Your images use multi-stage builds and run as non-root users.

**Deliverable:** Dockerfile + Docker Hub/ECR image for your status app. Documented.

---

### Week 10: Docker Compose + NGINX Reverse Proxy

**Objectives:**

- Orchestrate multiple containers with Docker Compose
- Configure NGINX as a reverse proxy with SSL termination
- Understand upstream, proxy_pass, and headers

**Daily practice:**

```text
Day 1: Docker Compose — services, networks, depends_on, environment files
Day 2: Compose file for your app: web app + nginx + postgres
Day 3: NGINX reverse proxy config — proxy_pass, headers, timeouts
Day 4: SSL with Let's Encrypt + Certbot (if you have a domain)
       OR self-signed cert for local/dev
Day 5: NGINX logging — access logs + error logs in structured format
Day 6-7: Deploy your compose stack to your EC2 instance from Phase 2
```

**NGINX config pattern:**

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://app:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

**Checkpoint:** Your app is accessible at `https://yourdomain.com`, served through NGINX with SSL, all running in containers on your EC2 instance.

**Deliverable:** `docker-compose.yml`, NGINX config, deployment script, and working HTTPS endpoint.

---

### Week 11: Monitoring with Prometheus and Grafana

**Objectives:**

- Instrument your app with metrics
- Configure Prometheus to scrape targets
- Build a Grafana dashboard from scratch

**Daily practice:**

```text
Day 1: Prometheus concepts — metrics types, labels, scrape configs, PromQL basics
Day 2: Add Prometheus + Node Exporter to your compose stack
Day 3: Add cAdvisor for container metrics
Day 4: Basic PromQL — rate(), histogram_quantile(), up metric
Day 5: Add Grafana to compose stack, connect to Prometheus datasource
Day 6-7: Build a dashboard: CPU, memory, disk, HTTP request rate,
          error rate, response time (p50, p95, p99)
```

**Compose additions:**

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning
    ports:
      - "3000:3000"

  node-exporter:
    image: prom/node-exporter:latest
    pid: host
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
```

**Checkpoint:** You have a live Grafana dashboard showing real metrics from your running application. You can explain what each panel measures and why it matters.

**Deliverable:** Full monitoring stack in docker-compose.yml, Prometheus config, and a provisioned Grafana dashboard (exported as JSON and committed).

---

### Week 12: Portfolio Website + CI/CD + Final Polish

**Objectives:**

- Build a Hugo static site deployed to GitHub Pages
- Automate publishing with a GitHub Actions CI/CD pipeline
- Understand the core concepts of continuous integration and delivery
- Tie all three projects together with documentation
- Prepare for technical interviews

**Why Hugo + GitHub Pages:** GitHub Pages gives you a real public URL backed by a CDN, HTTPS out of the box, and zero server cost. Hugo (written in Go) builds sites in milliseconds and is used in production by large engineering orgs. The CI/CD pipeline you write here introduces a skill that appears in virtually every cloud engineering job description.

**Daily practice:**

```text
Day 1: Install Hugo. Run `hugo new site portfolio`. Understand the
        content/, layouts/, static/, and config.toml structure.
        Pick a theme (PaperMod or Terminal are clean and fast).

Day 2: Create content pages for each project using Hugo's content model.
        Write project case studies in Markdown.
        Preview locally with `hugo server -D`.

Day 3: Configure GitHub Pages — create `yourusername.github.io` repo,
        set source to gh-pages branch. Test with a placeholder page.

Day 4: Write your GitHub Actions workflow (.github/workflows/deploy.yml)
        that builds and publishes Hugo on every push to main.
        Understand each step: checkout, setup-go, hugo build, deploy.

Day 5: Connect a custom domain (optional but recommended).
        Add CNAME file, configure DNS, verify HTTPS is active.

Day 6: Write project case studies — architecture, decisions, lessons.
        Record a 3–5 minute walkthrough video for each project (Loom).

Day 7: Final polish — hugo build --minify, check all links,
        tag portfolio repo v1.0.0, update all project READMEs
        with portfolio link. Technical interview prep.
```

**Your GitHub Actions CI/CD pipeline:**

```yaml
# .github/workflows/deploy.yml
name: Deploy Hugo Site

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: "latest"
          extended: true

      - name: Build
        run: hugo --minify

      - name: Deploy to GitHub Pages
        if: github.ref == 'refs/heads/main'
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

**What this pipeline teaches:**

- **Triggers:** `on: push` and `on: pull_request` — understand the difference between running on merge vs. on every PR
- **Jobs and steps:** A job is a virtual machine; steps are commands that run sequentially inside it
- **The `if` condition:** The deploy step only runs on `main` — PRs still build (so you catch broken Hugo syntax) but don't deploy
- **`GITHUB_TOKEN`:** GitHub injects this automatically; you never store your own credentials in the workflow
- **Build vs. deploy separation:** Build always runs. Deploy is conditional. This is the core CI/CD pattern.

**Extend it — add a lint/check job:**

```yaml
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check Markdown links
        uses: lycheeverse/lychee-action@v2
        with:
          args: --verbose content/**/*.md
```

Running lint and build as separate jobs that the deploy job `needs` teaches job dependencies — a pattern you'll use when adding Terraform plan checks, Docker image scans, and test suites to real pipelines.

**Your portfolio must include:**

- A home page with your name, focus area, and links to projects
- A dedicated page for each project with architecture diagram, decisions, and demo video
- Links to all GitHub repos
- A working GitHub Actions badge in your portfolio README showing build status
- A contact method

---

## GitHub Repository Templates

### Project 1: Local Lab (`vagrant-multinode-lab`)

```text
vagrant-multinode-lab/
├── Vagrantfile
├── Makefile
├── README.md
├── docs/
│   ├── architecture-diagram.png
│   └── decisions.md
├── scripts/
│   ├── provision.sh
│   ├── health-check.sh
│   └── setup-ssh.sh
└── configs/
    ├── nginx.conf
    └── sshd_config
```

### Project 2: Cloud Infrastructure (`aws-terraform-infra`)

```text
aws-terraform-infra/
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
├── backend.tf
├── docs/
│   ├── architecture-diagram.png
│   ├── decisions.md
│   └── cost-estimate.md
└── modules/
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── ec2/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── alb/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Portfolio Site (`yourusername.github.io`)

```text
yourusername.github.io/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── content/
│   ├── _index.md
│   └── projects/
│       ├── vagrant-lab.md
│       ├── aws-infra.md
│       └── prod-stack.md
├── static/
│   ├── CNAME
│   └── diagrams/
├── themes/
│   └── PaperMod/             # git submodule
└── hugo.toml
```

### Project 3: Production Stack (`production-app-stack`)

```text
production-app-stack/
├── README.md
├── docker-compose.yml
├── docker-compose.prod.yml
├── Makefile
├── docs/
│   ├── architecture-diagram.png
│   ├── decisions.md
│   └── runbook.md
├── app/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── src/
├── nginx/
│   ├── nginx.conf
│   └── conf.d/
│       └── default.conf
├── monitoring/
│   ├── prometheus.yml
│   └── grafana/
│       └── provisioning/
│           ├── dashboards/
│           │   └── dashboard.json
│           └── datasources/
│               └── prometheus.yml
└── scripts/
    ├── deploy.sh
    └── backup.sh
```

---

## README Template (Use for All Projects)

```markdown
# Project Name

> One sentence describing what this is and why it exists.

## Architecture

![Architecture Diagram](docs/architecture-diagram.png)

Brief description of how the pieces fit together.

## What This Demonstrates

- Skill 1 (e.g., Terraform module design)
- Skill 2 (e.g., VPC networking with public/private subnets)
- Skill 3 (e.g., least-privilege IAM)

## Stack

| Component | Technology | Why |
| --------- | ---------- | --- |
| IaC | Terraform | Industry standard, provider-agnostic |
| Cloud | AWS | Largest market share, rich free tier |
| OS | Ubuntu 22.04 LTS | LTS stability, wide tooling support |

## Quick Start

### Prerequisites
- Terraform >= 1.5
- AWS CLI configured with appropriate permissions
- (Any other requirements)

### Deploy

\`\`\`bash
# Clone the repo
git clone https://github.com/yourusername/project-name

# Copy and fill in variables
cp terraform.tfvars.example terraform.tfvars

# Deploy
terraform init
terraform plan
terraform apply
\`\`\`


## Design Decisions

See [docs/decisions.md](docs/decisions.md) for detailed architecture decision records.

Key decisions:
- **Why private subnets for app tier:** Reduces attack surface. App servers have no
  reason to be directly reachable from the internet.
- **Why ALB over NLB:** HTTP/HTTPS routing, host-based routing for future services,
  built-in SSL termination.

## Cost

Estimated monthly cost: ~$X
- EC2 t3.micro: $X
- NAT Gateway: $X
- ALB: $X

See [docs/cost-estimate.md](docs/cost-estimate.md) for full breakdown.

## What I'd Do Differently at Scale

- Add auto-scaling groups for the app tier
- Use RDS instead of a self-managed database
- Implement centralized logging with CloudWatch or ELK

## License

MIT
```

---

## Architecture Decision Record Template

Create `docs/decisions.md` in every project:

```markdown
# Architecture Decisions

## ADR-001: Why Terraform over CloudFormation

**Decision:** Use Terraform for all infrastructure provisioning.

**Context:** The project needed an IaC tool. Both Terraform and CloudFormation
are viable for AWS.

**Decision Drivers:**
- Terraform is cloud-agnostic — skills transfer to Azure/GCP
- HCL is more readable than YAML/JSON CloudFormation
- Terraform has a larger ecosystem of community modules
- More common in job postings

**Tradeoffs:**
- CloudFormation has tighter AWS integration (drift detection, etc.)
- Terraform state management adds operational overhead

## ADR-002: Why a NAT Gateway over a NAT Instance

**Decision:** Use AWS managed NAT Gateway.

**Context:** Private subnet instances need outbound internet access.

**Decision Drivers:**
- NAT Gateway is fully managed — no patching, no single point of failure
- Higher throughput ceiling than NAT instances
- Worth the cost (~$32/month) for production parity

**Tradeoffs:**
- Costs money (NAT instances are cheaper but fragile)
- For a personal project, a NAT instance would be acceptable
```

---

## Commit History Best Practices

Recruiters and hiring managers look at commit history. Make it tell a story.

**Good commit messages follow this pattern:**

```text
<type>(<scope>): <short description>

[optional body explaining WHY, not what]
```

**Types:** `feat`, `fix`, `docs`, `refactor`, `chore`, `test`

**Examples:**

```text
feat(vpc): add private subnets across two availability zones

Private subnets isolate app tier from direct internet exposure.
Using two AZs for redundancy even though this is a single-instance setup —
demonstrates production thinking.

fix(security-group): restrict bastion SSH to specific CIDR block

Was open to 0.0.0.0/0. Changed to home IP CIDR. In production this
would be a VPN endpoint.

docs(readme): add architecture diagram and cost breakdown

chore(terraform): run terraform fmt and fix variable descriptions
```

**What to avoid:**

- Single-letter commits: `a`, `fix`, `update`
- Batch commits: "add everything"
- Force-pushing to main after initial push
- Committing secrets (use `terraform.tfvars` in `.gitignore`)

**Commit cadence that impresses:** Small, frequent commits showing your thinking. Not one giant commit per day.

---

## Making Projects Stand Out to Recruiters

### The things that actually matter

**1. A working demo link or video**
Recruiters spend 60 seconds on a GitHub repo. A 3-minute video of you walking through a working deployment is worth more than 500 lines of perfect Terraform. Use Loom.

**2. Architecture diagrams**
Every project needs one. Use draw.io (free, no account required). Export as PNG and commit it. Diagrams signal systems thinking.

**3. A "What I'd Do Differently" section**
This is counterintuitive, but it signals maturity. Showing that you understand the tradeoffs you made — and what production would require — is more impressive than pretending your project is perfect.

**4. Documented design decisions**
The ADR template above. One page of "why I chose X over Y" communicates more engineering judgment than the code itself.

**5. A README that passes the stranger test**
Hand your laptop to someone who doesn't know you. They should be able to clone the repo and follow the README to a working deployment. If they can't, rewrite it.

**6. Clean, consistent structure**
Same folder conventions across all three projects. Same README structure. Same tagging/naming in AWS. This shows professionalism.

**7. Commit messages that tell a story**
Not just what you did — why. A commit message that says "restrict security group to VPN CIDR because 0.0.0.0/0 fails our security review" communicates real-world awareness.

---

## Portfolio Website Guide

**Stack:** Hugo (Go static site generator) + GitHub Pages + GitHub Actions.

This gives you a real public URL, HTTPS for free, zero server maintenance, and — most importantly — a working CI/CD pipeline that deploys on every commit to `main`. That pipeline is itself a portfolio item.

### Hugo site structure

```text
portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml        # CI/CD pipeline
├── content/
│   ├── _index.md             # Home page
│   └── projects/
│       ├── vagrant-lab.md    # Project 1 case study
│       ├── aws-infra.md      # Project 2 case study
│       └── prod-stack.md     # Project 3 case study
├── static/
│   └── diagrams/             # Architecture diagram PNGs
├── layouts/                  # Custom layout overrides (optional)
├── themes/
│   └── PaperMod/             # Git submodule
└── hugo.toml
```

### Hugo config (`hugo.toml`)

```toml
baseURL = "https://yourusername.github.io/"
languageCode = "en-us"
title = "Your Name | Cloud Engineer"
theme = "PaperMod"

[params]
  description = "Cloud engineer building real infrastructure."
  ShowReadingTime = true
  ShowShareButtons = false

[[params.socialIcons]]
  name = "github"
  url = "https://github.com/yourusername"

[[params.socialIcons]]
  name = "linkedin"
  url = "https://linkedin.com/in/yourprofile"
```

### What each project page should have

1. **Problem statement** — What were you trying to build and why?
2. **Architecture diagram** — Embed the PNG from your docs folder
3. **Key technical decisions** — 3–5 bullets, each with a "because..."
4. **What you learned** — Honest reflection, not marketing
5. **GitHub link** — Obvious and prominent
6. **Demo video or screenshot** — Proof it works (Loom embed or GIF)

### Custom domain and HTTPS

- Buy a cheap domain (~$12/year). `yourname.cloud` or `yourname.dev` reads well.
- Add a `CNAME` file to `static/` containing your domain
- Point your DNS `CNAME` record at `yourusername.github.io`
- GitHub Pages provisions the TLS cert automatically via Let's Encrypt

### CI/CD concepts this pipeline introduces

| Concept | What it means in practice |
| ------- | ------------------------- |
| Trigger | The event that starts the pipeline (push to main, pull request) |
| Job | An isolated virtual machine that runs a sequence of steps |
| Step | A single command or action within a job |
| Artifact | Output from a build step (here: the `public/` folder Hugo generates) |
| Conditional deploy | Build runs on every push; deploy only runs when merging to `main` |
| Secret injection | `GITHUB_TOKEN` is injected by the runner — you never store credentials |

When you interview, you should be able to draw this pipeline on a whiteboard and explain why build and deploy are separate concerns.

---

## Skill Assessment Framework

Use this at the end of Week 12 to evaluate your readiness. Answer each question honestly. If you can't answer it fluently, spend a day going back to fix it.

### Linux & Systems Administration

- [ ] Explain the difference between a process and a thread
- [ ] Debug a service that fails to start (what commands do you run?)
- [ ] Explain what happens when you run `ssh user@host`
- [ ] Write a Bash script that checks disk usage and alerts if over 80%
- [ ] Explain inodes and why they matter

### Networking

- [ ] Explain CIDR notation and calculate what `10.0.0.0/22` gives you
- [ ] Trace the path of an HTTP request from browser to server
- [ ] Explain the difference between a security group and a network ACL
- [ ] Explain what NAT does and when you need it
- [ ] Describe what DNS resolution looks like step by step

### Cloud (AWS)

- [ ] Explain the shared responsibility model with a specific example
- [ ] Design a VPC for a 3-tier web application on a whiteboard
- [ ] Explain how IAM roles are different from IAM users
- [ ] Describe the difference between an ALB and NLB
- [ ] Explain what an S3 bucket policy does vs an IAM policy

### Infrastructure as Code (Terraform)

- [ ] Explain what `terraform state` is and why remote state matters
- [ ] Explain what happens if two people run `terraform apply` at the same time
- [ ] Describe the difference between `terraform import` and `terraform apply`
- [ ] Walk through your module structure and explain why you structured it that way
- [ ] Explain a situation where `terraform destroy` would be dangerous

### Containers

- [ ] Explain the difference between a Docker image and a container
- [ ] Explain why you'd use multi-stage builds
- [ ] Describe how container networking works in Docker Compose
- [ ] Walk through what happens when `docker-compose up` runs
- [ ] Explain how volumes differ from bind mounts

### Monitoring & Observability

- [ ] Explain the four golden signals of monitoring
- [ ] Write a PromQL query that shows the 95th percentile response time
- [ ] Explain the difference between a counter and a gauge in Prometheus
- [ ] Describe what an SLO is and give an example
- [ ] Walk through your Grafana dashboard and explain every panel

### CI/CD & GitHub Actions

- [ ] Explain the difference between continuous integration and continuous delivery
- [ ] Describe what happens in your Hugo pipeline step-by-step
- [ ] Explain why the deploy step has an `if: github.ref == 'refs/heads/main'` condition
- [ ] Describe how you would add a Terraform plan check to a CI pipeline
- [ ] Explain what `GITHUB_TOKEN` is and why you don't need to create it yourself

### Soft Skills (Critical for Interviews)

- [ ] Walk me through your portfolio architecture in 5 minutes
- [ ] Describe a technical decision you made and the tradeoffs
- [ ] Explain something that broke during this project and how you debugged it
- [ ] What would you change if this needed to handle 10x the traffic?
- [ ] What's the biggest gap in your current skill set?

**Scoring:** If you can answer 80%+ of these fluently without notes, you are ready to apply for junior/associate cloud engineer roles. If you're below 60%, identify the weak areas and spend 2 more weeks on them before applying.

---

## The 90-Day Mindset

A few principles that separate people who finish this from people who don't:

**Ship > perfect.** A working `v1.0.0` with a few rough edges beats a never-deployed perfect architecture. Employers want to see that you finish things.

**Document as you go.** If you build something and don't document it, you'll spend 2 hours relearning it when you need to explain it in an interview. Write the README before you close the tab.

**Break things on purpose.** The most valuable learning in this program happens when something doesn't work. Resist the urge to Google immediately — sit with it for 20 minutes first.

**Commit every day.** Even if it's just updating a README. Your GitHub contribution graph is part of your portfolio.

**Build in public.** Share your progress on LinkedIn or Twitter/X. "I built a 3-node Vagrant lab this week and learned about static IPs and SSH hardening" is exactly the kind of post that gets you noticed by recruiters and engineers.

**The goal is not to learn everything.** The goal is to be able to learn anything — and to demonstrate that through the work you've shipped.

---

## Recommended Resources

### Free

- **Linux:** `man` pages, `tldr` (cleaner man pages), OverTheWire Bandit (gamified Linux)
- **AWS:** AWS Skill Builder free tier, AWS documentation (better than most books)
- **Terraform:** HashiCorp Learn (learn.hashicorp.com), official documentation
- **Networking:** Julia Evans' zines (jvns.ca), Beej's Guide to Network Programming
- **Docker:** Docker official docs, Play with Docker (free browser-based lab)
- **Prometheus/Grafana:** Official docs + the "Robust Perception" blog

### Paid (worth it if you can afford it)

- **Linux:** "The Linux Command Line" by William Shotts (~$15 used, free online)
- **AWS:** "AWS Certified Solutions Architect" by Adrian Cantrill (~$40 — best AWS course)
- **Terraform:** "Terraform: Up & Running" by Yevgeniy Brikman (~$35)

### Communities

- Reddit: r/aws, r/devops, r/linuxadmin
- Discord: DevOps Lounge, AWS Community
- Twitter/X: Follow @kelseyhightower, @mitchellh (Terraform creator), @bridgetkromhout

---

*This playbook is a living document. Update it as you learn. Add your own notes, decisions, and discoveries. The act of maintaining it is itself a cloud engineering skill.*

---

Version 1.0 | April 2026

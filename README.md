DevSecOps CI/CD Pipeline — Docker + Trivy + GitHub Actions
A security-first CI/CD pipeline that automatically builds, scans, and publishes Docker images. Every code push triggers a full vulnerability scan using Trivy — any image with CRITICAL CVEs is automatically blocked from reaching Docker Hub.

What This Project Does
This project implements a complete DevSecOps pipeline where security is built into every stage of delivery — not added as an afterthought:

GitHub Actions triggers automatically on every push to main
Docker builds a minimal, hardened image using a non-root user
Trivy scans the image for known CVEs across OS packages and dependencies
Python script counts CRITICAL vulnerabilities and blocks the pipeline if any are found
Docker Hub only receives clean, verified images


Architecture
Developer pushes code
        │
        ▼
GitHub Actions triggered
        │
        ├── 1. Build Docker image
        │
        ├── 2. Run Trivy CVE scan
        │         │
        │         ├── CRITICAL found? → ❌ Pipeline blocked
        │         │
        │         └── Clean? → ✅ Continue
        │
        └── 3. Push verified image to Docker Hub

Tech Stack
ToolPurposeCostGitHub ActionsCI/CD automationFreeDockerContainer build & packagingFreeTrivyVulnerability scanningFree / Open SourcePythonCVE count & gate logicFreeFlaskSample applicationFreeDocker HubImage registryFree
Total cost: $0

How to Run Locally
1. Build the image
bashdocker build -t devsecops-app:latest .
2. Run the app
bashdocker run -p 5000:5000 devsecops-app:latest
Open http://localhost:5000 — you should see:
json{"status": "healthy", "version": "1.0.0"}
3. Run Trivy scan locally
bashbrew install trivy
trivy image devsecops-app:latest

Pipeline Walkthrough
Step 1 — Build
yaml- name: Build Docker image
  run: docker build -t devsecops-app:${{ github.sha }} .
Every image is tagged with the exact git commit SHA — making every build fully traceable and reproducible.
Step 2 — Scan
yaml- name: Run Trivy vulnerability scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: devsecops-app:${{ github.sha }}
    severity: CRITICAL,HIGH
Trivy checks every OS package and Python dependency against the latest CVE database.
Step 3 — Gate
yaml- name: Check for CRITICAL vulnerabilities
  run: |
    CRITICAL=$(cat trivy-results.json | python3 -c "
    import json, sys
    data = json.load(sys.stdin)
    count = sum(1 for r in data.get('Results', [])
                for v in r.get('Vulnerabilities', [])
                if v.get('Severity') == 'CRITICAL')
    print(count)")
    if [ "$CRITICAL" -gt "0" ]; then
      exit 1
    fi
```
If any CRITICAL CVEs are found the pipeline exits with code 1 — blocking the push entirely.

### Step 4 — Publish
Only images that pass the security gate are pushed to Docker Hub. No human approval needed — the gate is fully automated.

---

## Security Best Practices Applied

**Non-root Docker user** — the container runs as `appuser` not root, reducing the blast radius of any exploit

**Minimal base image** — `python:3.12-slim` instead of full Python image, reducing attack surface by ~60%

**Pinned dependencies** — `flask==3.0.0` instead of `flask` ensures reproducible, auditable builds

**Commit SHA tagging** — every image is tagged with its exact git commit, making rollbacks instant and traceable

**Automated security gate** — CRITICAL CVEs block deployment automatically, no manual review required

---

## Key Technical Decisions

**Why Trivy over Snyk or other scanners?**
Trivy is fully open source, requires zero account setup, runs entirely in the pipeline with no external API calls, and covers OS packages, language dependencies, and Dockerfile misconfigurations in a single scan.

**Why block only CRITICAL and not HIGH?**
CRITICAL CVEs have known exploits and pose immediate risk. HIGH vulnerabilities are tracked but blocking on them would cause too many false positives and slow down legitimate releases — a common real-world tradeoff.

**Why a Python gate script instead of Trivy's built-in exit-code?**
The Python script gives full control over the logic — for example it could be extended to allow specific CVE IDs, set different thresholds per environment, or post a formatted Slack alert with remediation suggestions.

---

## Project Structure
```
devsecops-pipeline/
├── app/
│   └── main.py                    # Flask application
├── .github/
│   └── workflows/
│       └── pipeline.yml           # CI/CD pipeline definition
├── Dockerfile                     # Hardened container build
├── requirements.txt               # Pinned Python dependencies
└── README.md

What I Learned

How to write a security-hardened Dockerfile using non-root users and minimal base images
How Trivy scans container images against CVE databases
How to implement automated security gates in CI/CD pipelines
The real-world tradeoff between blocking on CRITICAL vs HIGH vulnerabilities
How to make every build fully traceable using git commit SHA tagging

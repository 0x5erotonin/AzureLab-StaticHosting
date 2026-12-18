# Azure Lab 01 — Hosting a Static Website on Azure Blob Storage

![Azure](https://img.shields.io/badge/Azure-Blob%20Storage-0078D4?logo=microsoftazure&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)
![Time](https://img.shields.io/badge/Time-~30%20min-lightgrey)
![Cost](https://img.shields.io/badge/Cost-Pennies%20(LRS)-brightgreen)

A serverless, public website built with Azure Blob Storage's **static website** feature: no VMs, no web server, no OS to patch. The lab covers how PaaS hosting works, and then looks at it from a security engineer's point of view: what's exposed, what's protected by default, and what I'd harden before calling it production-ready.

## Video walkthrough

[![Watch the walkthrough on Loom](https://cdn.loom.com/sessions/thumbnails/89db9f2317c34f9fafa8fd44f568a780-with-play.gif)](https://www.loom.com/share/89db9f2317c34f9fafa8fd44f568a780)

[Watch the full walkthrough on Loom](https://www.loom.com/share/89db9f2317c34f9fafa8fd44f568a780)

---

## Table of contents

- [Video walkthrough](#video-walkthrough)
- [What this lab shows](#what-this-lab-shows)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Quick start (Azure CLI)](#quick-start-azure-cli)
- [Validation](#validation)
- [Security review](#security-review)
- [Clean up](#clean-up)
- [Lessons learned](#lessons-learned)
- [Next steps](#next-steps)

---

## What this lab shows

| Skill | How it shows up here |
|---|---|
| Azure resource organization | Resource group and naming convention (`rg-lab01-<name>`, `stlab01<name>`) |
| PaaS / serverless hosting | Static website endpoint serves content straight from the `$web` container |
| Infrastructure from the CLI | Repeatable `deploy.sh` / `cleanup.sh` scripts alongside the portal steps |
| Identity-based data access | Uploads use Entra ID (`--auth-mode login`) with **Storage Blob Data Contributor** instead of account keys |
| Secure defaults | HTTPS only, TLS 1.2 minimum, anonymous blob access disabled on the blob endpoint |
| Verification | `curl` checks for the 200 / 404 behavior and HTTPS enforcement |
| Cost and lifecycle hygiene | LRS redundancy, full teardown by deleting the resource group |

---

## Architecture

### High-level overview

```mermaid
flowchart LR
    user(["Visitor<br/>(Internet)"])

    subgraph azure["Azure Subscription"]
        subgraph rg["Resource Group: rg-lab01-yourname (East US)"]
            subgraph sa["Storage Account: stlab01yourname<br/>Standard / LRS / StorageV2"]
                web["Static website endpoint<br/>https://stlab01yourname.zNN.web.core.windows.net"]
                blob["Blob endpoint<br/>https://stlab01yourname.blob.core.windows.net<br/>(private — no anonymous access)"]
                subgraph container["Container: $web"]
                    idx["index.html"]
                    err["404.html"]
                end
            end
        end
    end

    user -- "HTTPS GET (anonymous, read-only)" --> web
    web --> idx
    web -. "missing path" .-> err
    blob --- container
```

The static website endpoint is the only thing exposed to the public. It's read-only and serves whatever sits in `$web`. The regular blob endpoint for the same account stays private.

### Deployment flow and trust boundaries

```mermaid
flowchart TB
    subgraph local["Operator workstation"]
        dev["Engineer<br/>(Azure CLI / Portal)"]
        files["site/index.html<br/>site/404.html"]
    end

    subgraph control["Azure control plane (ARM)"]
        arm["Azure Resource Manager<br/>RBAC: Contributor on RG"]
    end

    subgraph data["Azure data plane"]
        sa["Storage Account<br/>Blob service"]
        web["$web container"]
    end

    entra["Microsoft Entra ID"]
    internet(["Public Internet"])

    dev -- "1. az login" --> entra
    dev -- "2. Create RG + storage account<br/>enable static website" --> arm
    arm --> sa
    dev -- "3. Upload files (OAuth token)<br/>RBAC: Storage Blob Data Contributor" --> web
    files --> dev
    internet -- "4. HTTPS GET (read-only)" --> web

    classDef boundary stroke-dasharray: 5 5
    class local,control,data boundary
```

| Boundary | Who crosses it | How it's controlled |
|---|---|---|
| Workstation → Entra ID | Engineer | Interactive sign-in (MFA through Conditional Access if configured) |
| Workstation → ARM (control plane) | Engineer | Azure RBAC on the resource group |
| Workstation → Blob data plane | Engineer | Entra ID token + Storage Blob Data Contributor scoped to the storage account |
| Internet → static website endpoint | Anyone | Read-only, HTTPS only (secure transfer required), TLS 1.2+ |

---

## Repository layout

```
azure-lab-01-static-website/
├── README.md                    # You are here
├── docs/
│   ├── lab-guide.md             # Full step-by-step (Portal + CLI), verification, troubleshooting
│   ├── security-review.md       # Attack surface, controls, hardening checklist
│   └── screenshots/             # Portal screenshots from my run of the lab
├── site/
│   ├── index.html               # Home page
│   └── 404.html                 # Custom error page
└── scripts/
    ├── deploy.sh                # One-shot deployment with secure defaults
    └── cleanup.sh               # Deletes the resource group
```

---

## Quick start (Azure CLI)

**Prerequisites:** an Azure subscription (Free Tier works), [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) 2.50+, and Owner or User Access Administrator on the subscription or resource group so you can assign yourself the data role.

```bash
git clone https://github.com/0x5erotonin/azure-lab-01-static-website.git
cd azure-lab-01-static-website

az login

# Storage account names: 3–24 chars, lowercase letters and numbers only, globally unique
export NAME="<yourname>"          # e.g. blayqe
./scripts/deploy.sh
```

The script prints the site URL when it finishes. For the click-through portal version and an explanation of every step, see **[docs/lab-guide.md](docs/lab-guide.md)**.

---

## Validation

```bash
URL=$(az storage account show -n "stlab01${NAME}" -g "rg-lab01-${NAME}" \
      --query "primaryEndpoints.web" -o tsv)

curl -s -o /dev/null -w "%{http_code}\n" "$URL"              # expect 200
curl -s -o /dev/null -w "%{http_code}\n" "${URL}nope.html"   # expect 404 (serves 404.html)
curl -s -o /dev/null -w "%{http_code}\n" "${URL/https/http}" # expect 400 (HTTP rejected)
```

| Check | Expected result |
|---|---|
| Home page | `200`, "Hello from the Cloud!" |
| Missing page | `404`, custom 404 page shown |
| Plain HTTP | Rejected, because secure transfer is required |
| Anonymous read on the blob endpoint | Denied (`PublicAccessNotPermitted` / `ResourceNotFound`) |

<!-- Add your screenshots: -->
<!-- ![Live site](docs/screenshots/live-site.png) -->
<!-- ![Static website blade](docs/screenshots/static-website-enabled.png) -->

---

## Security review

The full write-up is in **[docs/security-review.md](docs/security-review.md)**. The short version:

**Protected by default or configured here**
- No compute to patch or harden, so there's no OS, SSH/RDP or web server attack surface
- HTTPS enforced, minimum TLS 1.2
- Anonymous access disabled on the blob endpoint, so only the static website endpoint is public
- Uploads use Entra ID identities and RBAC instead of shared account keys

**Accepted risk for a lab**
- Content in `$web` is public by design, so anything uploaded there is world-readable
- No WAF, DDoS shielding beyond platform defaults, or custom security headers (CSP, HSTS)
- No logging enabled out of the box

**What I'd add for production:** Azure Front Door (WAF, custom domain with managed TLS, security headers), diagnostic settings to Log Analytics, Defender for Storage, disabling shared key access, and a resource lock or CI/CD pipeline so content changes go through review.

---

## Clean up

```bash
./scripts/cleanup.sh
# or: az group delete -n "rg-lab01-${NAME}" --yes --no-wait
```

Deleting the resource group removes the storage account and everything in it.

---

## Lessons learned

- **The file name is case-sensitive.** `Index.html` or `index.txt` returns a 404. Only `index.html` in `$web` works.
- **Storage account names are globally unique** across all of Azure, not just your subscription.
- **There are two endpoints with different exposure.** The static website endpoint (`*.web.core.windows.net`) is public. The blob endpoint (`*.blob.core.windows.net`) follows the container's access level, and `$web` is private.
- **The control plane and data plane use separate RBAC roles.** Contributor lets you create the account but doesn't let you upload blobs with an Entra token. That needs a data role.

---

## Next steps

- [ ] Put Azure Front Door in front of the site (custom domain, managed certificate, WAF)
- [ ] Send `StorageRead` / `StorageWrite` logs to Log Analytics and write a KQL query for unexpected writes to `$web`
- [ ] Deploy content with GitHub Actions using OIDC federated credentials, with no stored secrets
- [ ] Rebuild the infrastructure as Bicep

---

**Author:** Blayqe Forbes · [LinkedIn](https://www.linkedin.com/in/bforbes07/) · [GitHub](https://github.com/0x5erotonin)

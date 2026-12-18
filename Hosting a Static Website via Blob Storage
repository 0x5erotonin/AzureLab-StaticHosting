# Lab Guide — Hosting a Static Website on Azure Blob Storage

| | |
|---|---|
| **Estimated time** | 30 minutes |
| **Difficulty** | Beginner |
| **Cost** | A few cents or less with Standard LRS, and $0 once cleaned up |

This guide covers each step two ways: the **Azure Portal** (click-through) and the **Azure CLI** (repeatable). Every step ends with a check so you know it worked before moving on.

---

## 1. Objective

Deploy a public website without building a server. Azure Blob Storage's static website feature serves HTML, CSS, JS and images straight from a storage container. You manage the content and Azure manages the infrastructure, which is the core idea behind **PaaS / serverless** hosting.

## 2. Architecture

```mermaid
flowchart LR
    user(["Visitor (Internet)"]) -- "HTTPS" --> url["Primary endpoint<br/>stlab01yourname.zNN.web.core.windows.net"]
    url --> sa["Storage Account<br/>stlab01yourname"]
    sa --> c["$web container"]
    c --> i["index.html"]
    c -.-> e["404.html"]
```

## 3. Prerequisites

- [ ] Active Azure subscription (Free Tier is fine)
- [ ] A text editor (VS Code, Notepad, TextEdit)
- [ ] *(CLI path)* Azure CLI 2.50+ and `az login` completed
- [ ] *(CLI path)* Permission to assign roles on the resource group (Owner or User Access Administrator)

## 4. Variables (naming convention)

Set these once. Every command below uses them.

| Variable | Value | Notes |
|---|---|---|
| `NAME` | `<yourname>` | Lowercase letters and numbers only |
| `RG` | `rg-lab01-${NAME}` | Resource group |
| `LOCATION` | `eastus` | Portal shows "(US) East US" |
| `SA` | `stlab01${NAME}` | 3–24 chars, lowercase letters and numbers, **globally unique** |

```bash
export NAME="<yourname>"
export RG="rg-lab01-${NAME}"
export LOCATION="eastus"
export SA="stlab01${NAME}"
```

---

## 5. Step-by-step

### Phase 1 — Create the resource group

A resource group is a logical container. Everything in this lab goes in one, so cleanup is a single delete.

**Portal**
1. Sign in to [portal.azure.com](https://portal.azure.com).
2. Search **Resource groups** → **+ Create**.
3. **Subscription:** yours · **Resource group:** `rg-lab01-<yourname>` · **Region:** (US) East US.
4. **Review + create** → **Create**.

**CLI**
```bash
az group create --name "$RG" --location "$LOCATION"
```

✅ **Verify:** `az group show -n "$RG" --query properties.provisioningState -o tsv` returns `Succeeded`.

---

### Phase 2 — Create the storage account

**Portal**
1. Search **Storage accounts** → **+ Create**.
2. **Basics** tab:
   - **Resource group:** `rg-lab01-<yourname>`
   - **Storage account name:** `stlab01<yourname>`
   - **Region:** (US) East US
   - **Performance:** Standard
   - **Redundancy:** Locally-redundant storage (LRS), the cheapest option
3. **Advanced** tab (security settings, shown as defaults in current portal versions):
   - **Require secure transfer for REST API operations:** ✅ Enabled
   - **Allow enabling anonymous access on individual containers:** ❌ Disabled
   - **Minimum TLS version:** Version 1.2
4. **Review + create** → wait for validation → **Create** → **Go to resource**.

**CLI**
```bash
az storage account create \
  --name "$SA" \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --sku Standard_LRS \
  --kind StorageV2 \
  --https-only true \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false
```

> **Why these flags?** `--https-only` rejects plain HTTP. `--min-tls-version TLS1_2` blocks old, weak protocol versions. `--allow-blob-public-access false` keeps the regular blob endpoint private. The static website endpoint stays public either way, because that's how the feature works.

✅ **Verify:**
```bash
az storage account show -n "$SA" -g "$RG" \
  --query "{https:enableHttpsTrafficOnly, tls:minimumTlsVersion, anon:allowBlobPublicAccess}" -o table
```
Expect `True`, `TLS1_2`, `False`.

---

### Phase 3 — Grant yourself data-plane access (CLI path)

Creating the account uses **control-plane** permissions (Contributor). Uploading blobs with your Entra ID identity uses **data-plane** permissions, which is a separate role. Assigning it means you never have to handle the account's shared keys.

```bash
SA_ID=$(az storage account show -n "$SA" -g "$RG" --query id -o tsv)
ME=$(az ad signed-in-user show --query id -o tsv)

az role assignment create \
  --assignee-object-id "$ME" \
  --assignee-principal-type User \
  --role "Storage Blob Data Contributor" \
  --scope "$SA_ID"
```

> Role assignments can take **1–5 minutes** to take effect. If an upload returns `AuthorizationPermissionMismatch`, wait and retry.

✅ **Verify:** `az role assignment list --assignee "$ME" --scope "$SA_ID" --query "[].roleDefinitionName" -o tsv` shows `Storage Blob Data Contributor`.

*(Portal path: the portal uploads with your signed-in session. If it says you lack permissions, add the same role under **Access control (IAM)** on the storage account.)*

---

### Phase 4 — Enable static website hosting

**Portal**
1. In the storage account's left menu, under **Data management**, select **Static website**.
2. Set **Static website** to **Enabled**.
3. **Index document name:** `index.html`
4. **Error document path:** `404.html`
5. **Save**.
6. Copy the **Primary endpoint** URL (e.g. `https://stlab01yourname.z13.web.core.windows.net/`). This is your site's address.

**CLI**
```bash
az storage blob service-properties update \
  --account-name "$SA" \
  --static-website \
  --index-document index.html \
  --404-document 404.html \
  --auth-mode login

az storage account show -n "$SA" -g "$RG" --query "primaryEndpoints.web" -o tsv
```

> Enabling the feature creates the `$web` container automatically.

✅ **Verify:** `az storage container exists --account-name "$SA" -n '$web' --auth-mode login` returns `"exists": true`.

---

### Phase 5 — Create the website files

The files are in [`site/`](../site). To build them by hand, save this as `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First Cloud Site</title>
  <style>
    body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
    h1 { color: #0078d4; }
  </style>
</head>
<body>
  <h1>Hello from the Cloud!</h1>
  <p>This site is hosted on Azure Blob Storage.</p>
  <p>Deployed by: [Your Name]</p>
</body>
</html>
```

Then create a `404.html` (see [`site/404.html`](../site/404.html)).

---

### Phase 6 — Upload content

**Portal**
1. Left menu → **Data storage** → **Containers** → open **`$web`**.
2. **Upload** → choose `index.html` and `404.html` → **Upload**.

**CLI**
```bash
az storage blob upload-batch \
  --account-name "$SA" \
  --destination '$web' \
  --source ./site \
  --auth-mode login \
  --overwrite
```

> Use single quotes around `'$web'`. With double quotes, your shell treats `$web` as an empty variable.

✅ **Verify:** `az storage blob list --account-name "$SA" -c '$web' --auth-mode login --query "[].name" -o tsv` lists `404.html` and `index.html`.

---

### Phase 7 — Validation

```bash
URL=$(az storage account show -n "$SA" -g "$RG" --query "primaryEndpoints.web" -o tsv)

curl -s "$URL" | grep -o "Hello from the Cloud!"                  # page content
curl -s -o /dev/null -w "%{http_code}\n" "$URL"                    # 200
curl -s -o /dev/null -w "%{http_code}\n" "${URL}does-not-exist"    # 404
curl -s -o /dev/null -w "%{http_code}\n" "${URL/https/http}"       # HTTP rejected (400)
```

Open the URL in a browser. You should see **Hello from the Cloud!**

---

## 6. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `404 - The requested content does not exist` | File isn't named exactly `index.html` (case-sensitive), or it's in the wrong container | Rename to `index.html` and confirm it's in `$web` |
| `Storage account name is already taken` | Names are global across all of Azure | Add digits, e.g. `stlab01blayqe99` |
| `AuthorizationPermissionMismatch` on upload | Data role missing or not propagated yet | Complete Phase 3 and wait a few minutes |
| `$web` container not found | Static website not enabled, or shell expanded `$web` | Re-run Phase 4 and use single quotes |
| Browser downloads the file instead of showing it | Wrong `Content-Type` on the blob | Re-upload with `upload-batch` (sets the type automatically) or set `--content-type text/html` |
| `The account being accessed does not support http` | Secure transfer is required, which is expected | Use the `https://` URL |

---

## 7. Clean up

**Portal:** **Resource groups** → `rg-lab01-<yourname>` → **Delete resource group** → type the name → **Delete**.

**CLI**
```bash
az group delete --name "$RG" --yes --no-wait
```

✅ **Verify:** `az group exists -n "$RG"` returns `false` (after a few minutes).

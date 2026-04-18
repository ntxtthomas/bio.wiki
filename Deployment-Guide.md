# Deployment Guide

Step-by-step instructions for deploying the site to both targets.

---

## GitHub Pages (Phase 2)

**Live URL:** `https://ntxtthomas.github.io/bio/`

### Prerequisites

- The `ntxtthomas/bio` repo exists on GitHub
- GitHub Pages is enabled: **Settings → Pages → Source → Deploy from branch → `gh-pages`**
- The `GITHUB_TOKEN` secret is automatically available (no setup needed)

### How it works

Pushing to `main` triggers the **Deploy to GitHub Pages** workflow (`.github/workflows/deploy.yml`), which:

1. Checks out the repo
2. Installs dependencies via `npm install`
3. Runs `npx vite build --base /bio/` — sets the asset base path for a project site
4. Deploys the `dist/` output to the `gh-pages` branch via `peaceiris/actions-gh-pages`

GitHub Pages serves the `gh-pages` branch automatically.

### Manual trigger

You can re-run the workflow from **Actions → Deploy to GitHub Pages → Re-run jobs** without pushing new code.

### Base path gotcha

Because this is a **project site** (not a user/org site), assets must be requested relative to `/bio/`. The `--base /bio/` flag handles this at build time. The production AWS build uses the default base `/` — do not add `--base` there.

### Enabling Pages (first time only)

1. Go to **Settings → Pages**
2. Set **Source** to `Deploy from a branch`
3. Branch: `gh-pages` / folder: `/ (root)`
4. Save — GitHub will provision the site within ~1 minute

---

## AWS S3 + CloudFront (Phase 3)

**Live URL:** `https://terrythomas.com`

### Prerequisites

- AWS CLI installed and named profile configured: `aws configure --profile terrythomas`
- IAM user `terrythomas-deploy` created with S3 + CloudFront + Route 53 permissions
- Domain `terrythomas.com` registered and hosted in Route 53

---

### Step 1 — Configure AWS CLI profile

```bash
aws configure --profile terrythomas
# AWS Access Key ID:     <from IAM user terrythomas-deploy>
# AWS Secret Access Key: <from IAM user terrythomas-deploy>
# Default region:        us-east-1
# Default output format: json
```

Using a named profile isolates this project from any other AWS credentials on your machine.

---

### Step 2 — Create the S3 bucket

```bash
aws s3api create-bucket \
  --bucket terrythomas-bio \
  --region us-east-1 \
  --profile terrythomas
```

- **Do NOT enable static website hosting** — CloudFront serves the bucket directly via OAC
- **Do NOT enable public access** — the bucket stays private; only CloudFront can read it

---

### Step 3 — Request ACM certificate

1. **AWS Console → Certificate Manager → Request certificate**
2. **Region must be `us-east-1`** — CloudFront only reads ACM certs from us-east-1
3. Add domains: `terrythomas.com` and `*.terrythomas.com`
4. Select **DNS validation**
5. Click **Create records in Route 53** — AWS adds CNAME validation records automatically
6. Wait ~2 minutes for status **Issued**

Issued cert ARN: `arn:aws:acm:us-east-1:202986214088:certificate/ecd2fadb-cb00-40c5-9d6b-2ded4d4d2526`

---

### Step 4 — Create CloudFront distribution

1. **CloudFront → Create distribution**
2. **Origin domain:** select `terrythomas-bio` S3 bucket (not the static website endpoint)
3. **Origin access:** choose **Origin access control (OAC)** → create new OAC
4. Copy the S3 bucket policy shown and apply it: **S3 → Permissions → Bucket policy**
5. **Viewer protocol policy:** Redirect HTTP to HTTPS
6. **Default root object:** `index.html`
7. **Alternate domain names (CNAMEs):** `terrythomas.com`, `www.terrythomas.com`
8. **Custom SSL certificate:** select the ACM cert from Step 3
9. Create distribution — takes ~5 minutes to deploy globally

Distribution ID: `E2FFWLROKHM3W6`  
Distribution domain: `d1an4rr9xdqew9.cloudfront.net`

#### Add SPA error routing

**Error pages → Create custom error response** (do this twice):

| HTTP error code | Response page path | HTTP response code |
| --------------- | ------------------ | ------------------ |
| 403             | `/index.html`      | 200                |
| 404             | `/index.html`      | 200                |

Required so React handles all client-side routing — without this, direct URL loads return a 403 from S3.

---

### Step 5 — Route 53 DNS

Hosted zone: `Z1FPNOY91UMALK` (`terrythomas.com`)

Create two **A alias** records pointing to the CloudFront distribution:

| Record name              | Alias target                    |
| ------------------------ | ------------------------------- |
| `terrythomas.com` (apex) | `d1an4rr9xdqew9.cloudfront.net` |
| `www.terrythomas.com`    | `d1an4rr9xdqew9.cloudfront.net` |

DNS propagates within minutes since the domain is already hosted in Route 53.

---

### Step 6 — Set up local credentials

```bash
cp .env.example .env.local
# Edit .env.local:
# DISTRIBUTION_ID=E2FFWLROKHM3W6
```

`.env.local` is gitignored — never committed.

---

### Step 7 — Deploy

```bash
./scripts/deploy-aws.sh
```

This runs `npm run build`, syncs `dist/` to S3 (`--delete` removes stale files), then issues a CloudFront invalidation to flush the edge cache immediately.

---

### Subsequent deploys

Same command every time:

```bash
./scripts/deploy-aws.sh
```

The invalidation in the script ensures users always get the latest build — without it, CloudFront may serve stale assets until the cache TTL expires (up to 24h).

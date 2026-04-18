# Architecture Overview

Reference architecture for both hosting targets. This document doubles as a study reference for the GitHub Actions (GH-200) and AWS SAA-C03 certifications.

---

## GitHub Pages (GH-200 Reference)

### Architecture diagram

```
Developer pushes to main
        │
        ▼
┌─────────────────────────┐
│   GitHub Actions        │  (.github/workflows/deploy.yml)
│   ubuntu-latest runner  │
│                         │
│   npm install           │
│   vite build --base /bio│
│   → dist/               │
└────────────┬────────────┘
             │  peaceiris/actions-gh-pages
             ▼
     gh-pages branch (dist/ contents)
             │
             ▼
  GitHub Pages CDN (global edge)
             │
             ▼
  https://ntxtthomas.github.io/bio/
```

### Key concepts (GH-200 aligned)

| Concept                       | Detail                                                                                                                                                                                                                                                                                          |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pages branch model**        | `main` = source code. `gh-pages` = built output only. Never manually edit `gh-pages`.                                                                                                                                                                                                           |
| **Actions CI/CD**             | Workflow triggers on push to `main`. Uses `actions/checkout`, `actions/setup-node`, and `peaceiris/actions-gh-pages`.                                                                                                                                                                           |
| **`GITHUB_TOKEN`**            | Auto-injected secret. Granted `contents: write` permission to push to `gh-pages`. No manual secret setup required.                                                                                                                                                                              |
| **Concurrency**               | `cancel-in-progress: true` ensures only one deploy runs at a time — prevents race conditions on rapid pushes.                                                                                                                                                                                   |
| **Project site vs user site** | User site: `<user>.github.io` — served from root `/`. Project site: `<user>.github.io/<repo>` — must set `--base /<repo>/` at build time. This project uses `/bio/`.                                                                                                                            |
| **HTTPS**                     | Automatically provisioned by GitHub via Let's Encrypt for `*.github.io` domains. No configuration needed.                                                                                                                                                                                       |
| **Custom domain (optional)**  | Add a `CNAME` file to `public/` containing `terrythomas.com`. Add A records in Route 53 pointing to GitHub Pages IPs (`185.199.108-111.153`). GitHub auto-provisions HTTPS via ACM once DNS propagates. **Note:** This project reserves `terrythomas.com` for AWS — this is informational only. |
| **Base path behavior**        | `vite build --base /bio/` rewrites all asset URLs in the HTML output. Without this, JS/CSS 404s on a project site. Production (AWS) uses base `/`.                                                                                                                                              |

### Workflow file explained

```yaml
on:
  push:
    branches: [main] # triggers only on main — not feature branches
concurrency:
  group: pages
  cancel-in-progress: true # no parallel deploys
permissions:
  contents: write # allows pushing to gh-pages branch
```

---

## AWS S3 + CloudFront (SAA-C03 Reference)

### Architecture diagram

```
terrythomas.com / www.terrythomas.com
             │
             ▼
   ┌─────────────────────┐
   │      Route 53       │  Hosted zone: Z1FPNOY91UMALK
   │  A alias records    │  → d1an4rr9xdqew9.cloudfront.net
   └──────────┬──────────┘
              │
              ▼
   ┌──────────────────────────────────────────────────┐
   │                  CloudFront                      │  Distribution: E2FFWLROKHM3W6
   │                                                  │
   │  • HTTPS only (redirect HTTP → HTTPS)            │
   │  • ACM cert: terrythomas.com + *.terrythomas.com │
   │  • Default root object: index.html               │
   │  • Custom error: 403/404 → /index.html (200)     │
   │  • Global edge cache (300+ PoPs)                 │
   └───────────────────┬──────────────────────────────┘
                       │ OAC (Origin Access Control)
                       │ Signs requests with SigV4
                       ▼
            ┌─────────────────────┐
            │   S3 Bucket         │  terrythomas-bio (private)
            │                     │
            │  Static website     │
            │  hosting: OFF       │
            │                     │
            │  dist/ contents:    │
            │  index.html         │
            │  assets/            │
            │  resume.pdf         │
            └─────────────────────┘
```

### Key AWS resources

| Resource                   | Value                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------- |
| S3 bucket                  | `terrythomas-bio`                                                                     |
| CloudFront distribution ID | `E2FFWLROKHM3W6`                                                                      |
| CloudFront domain          | `d1an4rr9xdqew9.cloudfront.net`                                                       |
| ACM certificate ARN        | `arn:aws:acm:us-east-1:202986214088:certificate/ecd2fadb-cb00-40c5-9d6b-2ded4d4d2526` |
| Route 53 hosted zone       | `Z1FPNOY91UMALK`                                                                      |
| OAC ID                     | `E1J6QY5ZZRX0XT`                                                                      |
| IAM deploy user            | `terrythomas-deploy` (account `202986214088`)                                         |
| AWS CLI profile            | `terrythomas`                                                                         |

### Key concepts (SAA-C03 aligned)

| Concept                                  | Detail                                                                                                                                                                                                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **S3 private bucket**                    | Static website hosting is disabled. The bucket has no public access. Only CloudFront can read objects via the OAC-attached bucket policy. This is the current best-practice pattern — replaces the older public bucket + OAI approach.                                   |
| **OAC vs OAI**                           | **OAI (Origin Access Identity)** — legacy method, uses a special CloudFront user principal in the bucket policy. **OAC (Origin Access Control)** — current recommended method, uses SigV4 request signing and supports S3 SSE-KMS. Always use OAC for new distributions. |
| **CloudFront as CDN**                    | Static assets are cached at edge locations globally. Repeat visitors receive content from the nearest PoP, not from S3 — reduces latency and S3 request costs.                                                                                                           |
| **ACM — us-east-1 requirement**          | ACM certificates used with CloudFront **must** be in `us-east-1`, regardless of where your S3 bucket or users are. CloudFront is a global service that reads certs only from that region.                                                                                |
| **Custom error pages (SPA routing fix)** | React is a single-page app — all routes are handled client-side. S3 returns a 403 for any path that isn't a real file. Mapping 403 → `/index.html` (HTTP 200) lets React handle the path. 404 is mapped for the same reason.                                             |
| **Route 53 alias record**                | An alias A record points to the CloudFront domain. Unlike a CNAME, alias records work at the zone apex (`terrythomas.com`), have no extra DNS lookup cost, and automatically follow CloudFront IP changes.                                                               |
| **Edge caching**                         | CloudFront caches per `Cache-Control` headers from S3. Vite adds content hashes to asset filenames (e.g. `index-DqYlXs2A.js`) so they can be cached indefinitely. `index.html` should not be cached — invalidate on each deploy.                                         |
| **CloudFront invalidation**              | `aws cloudfront create-invalidation --paths "/*"` purges the edge cache after a deploy. Without this, users may see stale assets until TTL expires. First 1,000 invalidation paths/month are free.                                                                       |
| **Estimated cost**                       | S3 storage: ~$0.001/month. CloudFront: ~$0.01/GB transfer + $0.0075/10k HTTPS requests. Route 53 hosted zone: $0.50/month. For a personal site with low traffic: **< $1/month total**.                                                                                   |

### IAM permissions required

The `terrythomas-deploy` IAM user needs:

```json
[
  {
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:DeleteObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::terrythomas-bio",
      "arn:aws:s3:::terrythomas-bio/*"
    ]
  },
  {
    "Effect": "Allow",
    "Action": "cloudfront:CreateInvalidation",
    "Resource": "arn:aws:cloudfront::202986214088:distribution/E2FFWLROKHM3W6"
  }
]
```

### Deploy command

```bash
./scripts/deploy-aws.sh
```

`DISTRIBUTION_ID` is loaded automatically from `.env.local` (gitignored). See the [Deployment Guide](Deployment-Guide) for full setup steps.

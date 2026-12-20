# Security Workshop: secure deploy pipeline

A small demo site from a COMSATS security workshop. The site itself is a placeholder; the point of the repo is the **GitHub Actions pipeline** that checks every push before it reaches the server.

## Pipeline

Every push to `main` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). Each job runs only if the one before it passed.

```
push to main
   │
   ▼
1. php-lint      php -l on every .php file in public/
   │
   ▼
2. virus-scan    ClamAV with fresh signatures scans public/
   │
   ▼
3. deploy        rsync public/ to the server over SSH
```

## Security choices

- **Fail closed.** A PHP syntax error or a ClamAV hit stops the pipeline, so nothing broken or infected is deployed.
- **Secrets stay secret.** The SSH key comes from the `SSH_PRIVATE_KEY` repository secret. It's passed through an environment variable and written with `printf`, so it never shows up as a command argument or in the log. It's deleted at the end of the job even if the deploy fails.
- **Pinned host key.** `SSH_KNOWN_HOSTS` is supplied as a secret, so the runner won't trust an unknown server.
- **Least privilege.** The workflow token is read-only (`permissions: contents: read`). Deployed files get restrictive permissions (`D2750,F640`).
- **One deploy at a time.** `concurrency: deploy-production` stops two deploys from racing.

## Project structure

```
.
├── .github/workflows/deploy.yml   lint → scan → deploy pipeline
└── public/                        what gets deployed
    ├── index.html
    ├── info.php                   prints the PHP version to confirm PHP is served
    └── css/style.css
```

## Running it yourself

1. Put your site in `public/`.
2. Set `SITE_NAME` in the workflow to your site or Linux username.
3. In **Settings → Secrets and variables → Actions**, add `SSH_PRIVATE_KEY` (a key with no passphrase) and `SSH_KNOWN_HOSTS`.
4. Push to `main`, or start the workflow by hand from the **Actions** tab.

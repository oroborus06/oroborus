# OROBORUS — Portfolio

Personal portfolio of Arda Başaran.
Live at **[oroborus.works](https://oroborus.works)**.

Static HTML + React (via Babel standalone). No build step — just serve the folder.

---

## Local preview

Any static file server works. A couple of one-liners:

```bash
# Python 3
python3 -m http.server 8000

# Node (if you have it)
npx serve .
```

Then open `http://localhost:8000`.

---

## Deploy — GitHub Pages + custom domain (oroborus.works)

### 1. Create the GitHub repo

1. Sign in at [github.com](https://github.com) and create a new **public** repo called `oroborus`.
2. Do **not** add a README / .gitignore / license from the GitHub UI (this project already has them).

### 2. Push this folder

From inside the project folder on your machine:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/oroborus.git
git push -u origin main
```

Replace `<your-username>` with your actual GitHub username.

### 3. Enable GitHub Pages

1. On GitHub → your repo → **Settings** → **Pages**.
2. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / folder: `/ (root)` → **Save**.
3. Under **Custom domain**, enter: `oroborus.works` → **Save**.
4. Tick **Enforce HTTPS** once the cert provisions (can take a few minutes, up to 24 h).

The repo already includes a `CNAME` file with `oroborus.works`, so GitHub will pick it up automatically.

### 4. Point the domain at GitHub Pages (DNS)

At your registrar's DNS panel, add these records for the apex `oroborus.works`:

**A records — apex → GitHub Pages:**

| Type | Name | Value            |
|------|------|------------------|
| A    | @    | 185.199.108.153  |
| A    | @    | 185.199.109.153  |
| A    | @    | 185.199.110.153  |
| A    | @    | 185.199.111.153  |

**AAAA records (IPv6, optional but recommended):**

| Type | Name | Value                      |
|------|------|----------------------------|
| AAAA | @    | 2606:50c0:8000::153        |
| AAAA | @    | 2606:50c0:8001::153        |
| AAAA | @    | 2606:50c0:8002::153        |
| AAAA | @    | 2606:50c0:8003::153        |

**CNAME for the www redirect (optional but nice):**

| Type  | Name | Value                       |
|-------|------|-----------------------------|
| CNAME | www  | `<your-username>.github.io` |

Propagation typically takes a few minutes up to an hour. Then visit `https://oroborus.works`.

---

## Updating the site

Any push to `main` re-publishes the site:

```bash
git add .
git commit -m "update"
git push
```

GitHub Pages rebuilds within ~1 minute.
# oroborus
# oroborus
# oroborus
# oroborus

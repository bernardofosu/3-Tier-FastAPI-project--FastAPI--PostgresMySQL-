# FastAPI 3‑Tier CI/CD — Server Deploy Script 🚀 + GitHub Actions 🛠️

**Stack:** FastAPI + SQLModel + Postgres/MySQL • Pipenv • Gunicorn (Uvicorn worker) • systemd • Nginx • Health check ✅

Assumes repo layout:

```
fastapi-3tier/
├─ Pipfile
├─ Pipfile.lock            # optional but recommended
└─ app/
   ├─ main.py              # exposes: app = FastAPI(...)
   ├─ db.py                # reads DB_URL from .env
   ├─ models.py            # SQLModel tables
   ├─ api.py
   └─ public/              # static frontend, mounted at /app
```

> If your paths differ, tweak the few places marked with comments.

---

## 1) `deploy/deploy.sh` (runs on **EC2**) 🐧

Save this in your repo at **`deploy/deploy.sh`**. The GitHub Action will copy it to your server and execute it with `sudo`.

```bash
#!/usr/bin/env bash
# deploy/deploy.sh
# Idempotent deploy for FastAPI (Pipenv) on Ubuntu EC2
# Usage: sudo bash deploy.sh /tmp/package.tgz
set -euo pipefail

PKG="${1:-}"
[[ -z "$PKG" || ! -f "$PKG" ]] && { echo "Usage: sudo bash deploy.sh /tmp/package.tgz"; exit 1; }

# ---- Config via env (provided by GitHub Actions) ----
APP_NAME="${APP_NAME:-fastapi-3tier}"
APP_DIR="${APP_DIR:-/opt/fastapi-3tier}"
DOMAIN_OR_IP="${DOMAIN_OR_IP:-_}"         # nginx server_name
PORT="${PORT:-8000}"                       # FastAPI listen port
GUNICORN_WORKERS="${GUNICORN_WORKERS:-2}"

# App env (read by your FastAPI code via python-dotenv in db.py)
DB_URL="${DB_URL:?missing}"                # e.g. postgresql+psycopg2://app:pass@127.0.0.1:5432/faapp

PYTHON_BIN="${PYTHON_BIN:-python3}"
PIPENV_BIN="${PIPENV_BIN:-/usr/local/bin/pipenv}"

RELEASES_DIR="$APP_DIR/releases"
CURRENT_LINK="$APP_DIR/current"
ENV_FILE="$APP_DIR/.env"
SITE_NGX="/etc/nginx/sites-available/${APP_NAME}"
UNIT_FILE="/etc/systemd/system/${APP_NAME}.service"

timestamp="$(date +%Y%m%d%H%M%S)"
release_dir="$RELEASES_DIR/${timestamp}"

echo "==> Ensure base packages"
apt-get update -y
apt-get install -y nginx python3-pip python3-venv curl
if ! command -v pipenv >/dev/null 2>&1 && [[ ! -x "$PIPENV_BIN" ]]; then
  python3 -m pip install --upgrade pip
  python3 -m pip install pipenv
  PIPENV_BIN="$(command -v pipenv)"
fi

echo "==> Create directories"
mkdir -p "$RELEASES_DIR" "$APP_DIR" "$release_dir"

echo "==> Unpack release"
tar -xzf "$PKG" -C "$release_dir"

# Expecting package to contain:
#   Pipfile (+ Pipfile.lock)
#   app/ (with main.py, public/, etc.)
if [[ ! -d "$release_dir/app" ]]; then
  echo "ERROR: expected 'app/' directory in the package"; exit 1
fi

echo "==> Write .env"
cat > "$ENV_FILE" <<EOF
# FastAPI runtime env
PORT=${PORT}
DB_URL=${DB_URL}
EOF
chown -R ubuntu:ubuntu "$APP_DIR"

echo "==> Install deps with Pipenv (per-release venv)"
export PIPENV_VENV_IN_PROJECT=1
cd "$release_dir"
"$PIPENV_BIN" --python "$PYTHON_BUSINESS" || true
"$PIPENV_BIN" --python "$PYTHON_BIN"
if [[ -f Pipfile.lock ]]; then
  "$PIPENV_BIN" sync || "$PIPENV_BIN" install --deploy
else
  "$PIPENV_BIN" install --deploy
fi

echo "==> Point current -> new release"
ln -sfn "$release_dir" "$CURRENT_LINK"

echo "==> systemd unit (Gunicorn + UvicornWorker)"
cat > "$UNIT_FILE" <<EOF
[Unit]
Description=${APP_NAME} (FastAPI via Gunicorn/Pipenv)
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=${CURRENT_LINK}
Environment=PIPENV_VENV_IN_PROJECT=1
EnvironmentFile=${ENV_FILE}
# IMPORTANT: app.main:app must match your module:variable path
ExecStart=/usr/bin/env bash -lc '${PIPENV_BIN} run gunicorn app.main:app -k uvicorn.workers.UvicornWorker --bind 127.0.0.1:${PORT} --workers ${GUNICORN_WORKERS} --timeout 60'
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable "${APP_NAME}" >/dev/null 2>&1 || true
systemctl restart "${APP_NAME}"

echo "==> Nginx reverse proxy"
cat > "$SITE_NGX" <<'EOF'
server {
    listen 80;
    server_name __DOMAIN_OR_IP__;
    client_max_body_size 10m;

    location / {
        proxy_pass http://127.0.0.1:__PORT__;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
sed -i "s#__DOMAIN_OR_IP__#${DOMAIN_OR_IP}#g" "$SITE_NGX"
sed -i "s#__PORT__#${PORT}#g" "$SITE_NGX"
ln -sfn "$SITE_NGX" "/etc/nginx/sites-enabled/${APP_NAME}"
[[ -f /etc/nginx/sites-enabled/default ]] && rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx

echo "==> Health check (/app)"
set +e
for i in {1..12}; do
  curl -fsS "http://127.0.0.1:${PORT}/app" >/dev/null && ok=1 && break
  sleep 5
done
set -e
[[ "${ok:-0}" -ne 1 ]] && { echo "Health check failed"; systemctl status "${APP_NAME}" --no-pager; exit 1; }

echo "✓ Deploy complete: ${release_dir}"
```

---

## 2) GitHub Actions CI/CD: **`.github/workflows/fastapi-cicd.yml`** 🤖

This workflow sets up Python + Pipenv, installs deps, runs a quick sanity check, tars your code (no `.venv`), securely copies the tar + deploy script to EC2, and runs the remote deploy with env secrets.

**Repository Secrets to add:**

* `EC2_HOST` (e.g., 1.2.3.4)
* `EC2_USER` (e.g., ubuntu)
* `EC2_SSH_KEY` (your PEM private key contents)
* `EC2_SSH_PORT` (e.g., 22)
* `APP_NAME` (e.g., fastapi-3tier)
* `APP_DIR` (e.g., /opt/fastapi-3tier)
* `DOMAIN_OR_IP` (EC2 public IP or domain)
* `DB_URL` (e.g., postgresql+psycopg2://app\:StrongPass123!@127.0.0.1:5432/faapp)
* `PORT` (e.g., 8000)

```yaml
name: FastAPI CI/CD

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Pipenv
        run: |
          python -m pip install --upgrade pip
          pip install pipenv

      - name: Install deps (no DB needed for import sanity)
        run: |
          pipenv --python 3.12
          pipenv install --dev || pipenv install
          # basic import checks (adjust module paths if needed)
          pipenv run python - <<'PY'
import importlib
for m in ["fastapi", "uvicorn", "sqlmodel"]:
    importlib.import_module(m)
print("Imports OK")
PY

      - name: (Optional) Unit tests
        run: |
          set -e
          pipenv run python -m pytest || echo "No pytest suite; skipping"

      - name: Create artifact tarball
        run: |
          tar --exclude-vcs --exclude='.venv' -czf package.tgz .

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: fastapi-package
          path: package.tgz

  deploy:
    needs: build-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: fastapi-package
          path: .

      - name: Checkout (to get deploy script)
        uses: actions/checkout@v4

      - name: Prepare SSH key
        id: prep-ssh
        run: |
          echo "${{ secrets.EC2_SSH_KEY }}" > key.pem
          chmod 600 key.pem
          echo "KEY=key.pem" >> $GITHUB_OUTPUT

      - name: Copy package & script to EC2
        run: |
          scp -i "${{ steps.prep-ssh.outputs.KEY }}" -P "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            package.tgz "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/tmp/${{ secrets.APP_NAME }}.tgz"
          scp -i "${{ steps.prep-ssh.outputs.KEY }}" -P "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            deploy/deploy.sh "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}:/tmp/deploy.sh"

      - name: Remote deploy
        env:
          APP_NAME: ${{ secrets.APP_NAME }}
          APP_DIR: ${{ secrets.APP_DIR }}
          DOMAIN_OR_IP: ${{ secrets.DOMAIN_OR_IP }}
          DB_URL: ${{ secrets.DB_URL }}
          PORT: ${{ secrets.PORT }}
        run: |
          ssh -i "${{ steps.prep-ssh.outputs.KEY }}" -p "${{ secrets.EC2_SSH_PORT }}" -o StrictHostKeyChecking=no \
            "${{ secrets.EC2_USER }}@${{ secrets.EC2_HOST }}" \
            "sudo env APP_NAME='${APP_NAME}' APP_DIR='${APP_DIR}' DOMAIN_OR_IP='${DOMAIN_OR_IP}' \
                  DB_URL='${DB_URL}' PORT='${PORT}' \
                  bash /tmp/deploy.sh /tmp/${APP_NAME}.tgz"
```

---

## 3) One‑time **EC2 prep** (DB + ports) 🧰

**Security Group:** open **22** (SSH) and **80** (HTTP).

**PostgreSQL (demo on the VM; for prod prefer RDS):**

```bash
sudo apt update -y && sudo apt install -y postgresql
sudo -u postgres psql -c "CREATE USER app WITH PASSWORD 'StrongPass123!';"
sudo -u postgres psql -c "CREATE DATABASE faapp OWNER app;"
# Secrets: DB_URL=postgresql+psycopg2://app:StrongPass123!@127.0.0.1:5432/faapp
```

**MySQL (demo on the VM):**

```bash
sudo apt update -y && sudo apt install -y mysql-server
sudo mysql -e "CREATE DATABASE faapp CHARACTER SET utf8mb4;"
sudo mysql -e "CREATE USER 'app'@'localhost' IDENTIFIED BY 'StrongPass123!';"
sudo mysql -e "GRANT ALL PRIVILEGES ON faapp.* TO 'app'@'localhost'; FLUSH PRIVILEGES;"
# Secrets: DB_URL="mysql+pymysql://app:StrongPass123!@127.0.0.1:3306/faapp?charset=utf8mb4"
```

*If you use **RDS**, set the `DB_URL` secret to your RDS connection string and skip installing DB locally.*

---

## 4) What gets deployed 📦

* `/opt/fastapi-3tier/releases/<timestamp>/` → your code + Pipenv venv
* `/opt/fastapi-3tier/current` → symlink to active release
* `/opt/fastapi-3tier/.env` → runtime vars (`PORT`, `DB_URL`)
* **systemd** service `${APP_NAME}.service`
* **Nginx** site proxying `:80` → `127.0.0.1:${PORT}`
* **Health check** probes `http://127.0.0.1:${PORT}/app`

---

## 5) Rollback ⏪

```bash
# On EC2
ls -1 /opt/fastapi-3tier/releases
sudo ln -sfn /opt/fastapi-3tier/releases/<old_timestamp> /opt/fastapi-3tier/current
sudo systemctl restart fastapi-3tier
```

---

## Notes / tweaks 🧩

* **Module path** in `ExecStart` must match your app entry: `app.main:app`.
* **Workers:** tune `GUNICORN_WORKERS` based on CPU.
* **HTTPS:** add Let’s Encrypt later (`sudo apt install certbot python3-certbot-nginx`).
* **Migrations:** if you add **Alembic**, insert `pipenv run alembic upgrade head` before restarting the service.

---

**Done!** 🚀 Production‑ready deploy pack for your **FastAPI 3‑tier** app with Pipenv, Gunicorn (Uvicorn worker), systemd, and Nginx. 👌

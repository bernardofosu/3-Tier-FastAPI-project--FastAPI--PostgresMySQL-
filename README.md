# 3‑Tier Django (Pipenv) — Postgres first ✅, MongoDB option 🍃 — Local & EC2 🐧☁️

**Stack:** Django 5 + Gunicorn, **PostgreSQL** (rock‑solid default), **MongoDB** variant using the **official Django MongoDB Backend**, simple HTML template + minimal JSON API.

---

## 0) What you’ll get 🎯

* **Frontend:** simple HTML page.
* **Backend:** Django views + JSON API (`/api/items/...`).
* **DB:** Postgres by default. MongoDB variant provided.
* **Workflow:** Run locally with **Pipenv**, deploy on **AWS EC2** with **Gunicorn + Nginx + systemd**.

---

## 1) Project layout (same as before) 🧱

```
django-3tier/
├─ .env
├─ Pipfile / Pipfile.lock
├─ manage.py
├─ app/                      # Django project
│  ├─ __init__.py
│  ├─ settings.py
│  ├─ urls.py
│  └─ wsgi.py
└─ items/                    # Django app
   ├─ __init__.py
   ├─ admin.py
   ├─ apps.py   (created by Django)
   ├─ migrations/
   ├─ models.py
   ├─ urls.py
   ├─ views.py
   └─ templates/items/index.html
```

---

## 2) Initialize with **Pipenv** 🐍📦

> Use **Python 3.12** (great with Django 5.x)

```bash
pip install --user pipenv  # or: sudo apt install pipx && pipx install pipenv
mkdir django-3tier && cd django-3tier

# Create env and install core packages
pipenv --python 3.12
pipenv install "Django==5.*" gunicorn python-dotenv "psycopg2-binary"
```

**FYI:** Django **5.2** is current LTS.

**Create the project & app**

```bash
pipenv run django-admin startproject app .
pipenv run python manage.py startapp items
```

---

## 3) Minimal code (same functional demo) ✨

### `items/models.py` 🗄️

```python
from django.db import models

class Item(models.Model):
    title = models.CharField(max_length=200)
    done = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

### `items/views.py` 🧠

```python
from django.shortcuts import render
from django.http import JsonResponse, HttpResponseBadRequest, HttpResponseNotFound
from django.views.decorators.http import require_http_methods
from django.views.decorators.csrf import csrf_exempt
import json
from .models import Item

def index(request):
    return render(request, "items/index.html")

def list_items(_):
    data = list(Item.objects.order_by("-id").values())
    return JsonResponse(data, safe=False)

@csrf_exempt
@require_http_methods(["POST"])
def create_item(request):
    try:
        body = json.loads(request.body or "{}")
    except json.JSONDecodeError:
        return HttpResponseBadRequest("Invalid JSON")
    title = (body.get("title") or "").strip()
    if not title:
        return HttpResponseBadRequest("title required")
    it = Item.objects.create(title=title)
    return JsonResponse({"id": it.id, "title": it.title, "done": it.done, "created_at": it.created_at})

@csrf_exempt
@require_http_methods(["PUT"])
def update_item(request, item_id: int):
    try:
        it = Item.objects.get(pk=item_id)
    except Item.DoesNotExist:
        return HttpResponseNotFound("not found")
    try:
        body = json.loads(request.body or "{}")
    except json.JSONDecodeError:
        return HttpResponseBadRequest("Invalid JSON")
    if "title" in body: it.title = body["title"]
    if "done" in body: it.done = bool(body["done"])
    it.save()
    return JsonResponse({"id": it.id, "title": it.title, "done": it.done, "created_at": it.created_at})

@csrf_exempt
@require_http_methods(["DELETE"])
def delete_item(_, item_id: int):
    Item.objects.filter(pk=item_id).delete()
    return JsonResponse({}, status=204, safe=False)
```

### `items/urls.py` 🧭

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.index, name="home"),
    path("api/items/", views.list_items, name="list_items"),
    path("api/items/create/", views.create_item, name="create_item"),
    path("api/items/<int:item_id>/", views.update_item, name="update_item"),
    path("api/items/<int:item_id>/delete/", views.delete_item, name="delete_item"),
]
```

### `app/urls.py` 🛣️

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("items.urls")),
]
```

### `items/templates/items/index.html` 🧑‍🎨

```html
<!doctype html>
<html>
<head><meta charset="utf-8"><title>Django 3-Tier</title>
<style>body{font-family:system-ui;margin:2rem} li{margin:.25rem 0}</style></head>
<body>
<h1>Items</h1>
<form id="f"><input id="title" placeholder="New item title" required><button>Add</button></form>
<ul id="list"></ul>
<script>
async function load(){const r=await fetch("/api/items/");const d=await r.json();
const ul=document.getElementById("list"); ul.innerHTML="";
d.forEach(x=>{const li=document.createElement("li");
li.innerHTML=`<input type="checkbox" ${x.done?"checked":""} data-id="${x.id}" class="chk">
<input value="${x.title}" data-id="${x.id}" class="ttl"><button data-id="${x.id}" class="del">Delete</button>`;
ul.appendChild(li);});}

document.getElementById("f").addEventListener("submit", async e=>{
 e.preventDefault(); const t=document.getElementById("title").value.trim(); if(!t) return;
 await fetch("/api/items/create/",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({title:t})});
 document.getElementById("title").value=""; load();
});

document.getElementById("list").addEventListener("click", async e=>{
 if(e.target.className==="del"){const id=e.target.dataset.id; await fetch(`/api/items/${id}/delete/`,{method:"DELETE"}); load();}
});

document.getElementById("list").addEventListener("change", async e=>{
 if(e.target.className==="chk"||e.target.className==="ttl"){
  const id=e.target.dataset.id; const li=e.target.closest("li");
  const done=li.querySelector(".chk").checked; const title=li.querySelector(".ttl").value;
  await fetch(`/api/items/${id}/`,{method:"PUT",headers:{"Content-Type":"application/json"},body:JSON.stringify({title,done})});
  load();
 }});
load();
</script></body></html>
```

---

## 4) `app/settings.py` (env‑driven DB; works for Postgres) ⚙️

```python
import os, urllib.parse as urlparse
from pathlib import Path
from dotenv import load_dotenv
BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / ".env")

DEBUG = os.getenv("DEBUG", "0") == "1"
SECRET_KEY = os.getenv("SECRET_KEY", "insecure")
ALLOWED_HOSTS = os.getenv("ALLOWED_HOSTS", "").split(",")

INSTALLED_APPS = [
    "django.contrib.admin","django.contrib.auth","django.contrib.contenttypes",
    "django.contrib.sessions","django.contrib.messages","django.contrib.staticfiles",
    "items",
]
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware","django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware","django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware","django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
ROOT_URLCONF = "app.urls"
TEMPLATES = [{"BACKEND":"django.template.backends.django.DjangoTemplates","DIRS":[BASE_DIR/"templates"],"APP_DIRS":True,
              "OPTIONS":{"context_processors":[
                  "django.template.context_processors.debug","django.template.context_processors.request",
                  "django.contrib.auth.context_processors.auth","django.contrib.messages.context_processors.messages"]}}]
WSGI_APPLICATION = "app.wsgi.application"

# ---- DATABASE via DATABASE_URL (e.g., postgres://user:pass@host:5432/dbname)
db_url = os.getenv("DATABASE_URL","")
if db_url:
    p = urlparse.urlparse(db_url)
    ENGINE = "django.db.backends.postgresql" if p.scheme.startswith("postgres") else "django.db.backends.mysql"
    DATABASES = {"default": {"ENGINE": ENGINE,"NAME": p.path.lstrip("/"),"USER": p.username,
                             "PASSWORD": p.password,"HOST": p.hostname,"PORT": p.port or ""}}
else:
    DATABASES = {"default":{"ENGINE":"django.db.backends.sqlite3","NAME":BASE_DIR/"db.sqlite3"}}

STATIC_URL = "/static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
```

### `.env` (dev) 🧩

```
DEBUG=1
SECRET_KEY=change-me
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=postgres://postgres:postgres@127.0.0.1:5432/djapp
```

---

## 5) Run locally (Postgres in Docker) 🐳

```bash
# Start Postgres
docker run --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=djapp -p 5432:5432 -d postgres:16

# Migrate & run
pipenv run python manage.py makemigrations
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser   # optional
pipenv run python manage.py runserver 0.0.0.0:8000

# Open: http://127.0.0.1:8000/
```

---

## 6) Deploy to AWS EC2 (Ubuntu, with **Pipenv**) ☁️🐧

### A) Provision 🧾

Open ports **22** (SSH) and **80** (HTTP).

```bash
ssh -i /path/key.pem ubuntu@<EC2_PUBLIC_IP>
```

### B) System deps + Pipenv 🔧

```bash
sudo apt update -y
sudo apt install -y python3-venv python3-pip nginx postgresql
python3 -m pip install --user pipenv
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
```

### C) Database (quick demo; for prod use RDS) 🗄️

```bash
sudo -u postgres psql -c "CREATE USER app WITH PASSWORD 'StrongPass123!';"
sudo -u postgres psql -c "CREATE DATABASE djapp OWNER app;"
```

### D) App dir 📁

```bash
sudo mkdir -p /opt/django-3tier && sudo chown ubuntu:ubuntu /opt/django-3tier
# upload your project to /opt/django-3tier (scp/rsync)
cd /opt/django-3tier
pipenv --python 3.12
pipenv install "Django==5.*" gunicorn python-dotenv "psycopg2-binary"
pipenv run python manage.py collectstatic --noinput
cat > .env << 'EOF'
DEBUG=0
SECRET_KEY=please-change
ALLOWED_HOSTS=<EC2_PUBLIC_IP>,<your-domain>
DATABASE_URL=postgres://app:StrongPass123!@127.0.0.1:5432/djapp
EOF
pipenv run python manage.py migrate
```

### E) Gunicorn (systemd) 🔁

```bash
sudo tee /etc/systemd/system/django.service > /dev/null << 'EOF'
[Unit]
Description=Django 3-Tier (Gunicorn via Pipenv)
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/opt/django-3tier
Environment=PATH=/home/ubuntu/.local/bin:/usr/local/bin:/usr/bin
EnvironmentFile=/opt/django-3tier/.env
ExecStart=/usr/bin/env bash -lc 'cd /opt/django-3tier && pipenv run gunicorn app.wsgi:application --bind 127.0.0.1:8000 --workers 2 --timeout 60'
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now django
sudo systemctl status django --no-pager
```

### F) Nginx reverse proxy 🌐

```bash
sudo tee /etc/nginx/sites-available/django > /dev/null << 'EOF'
server {
    listen 80;
    server_name _;
    client_max_body_size 10m;

    location /static/ { alias /opt/django-3tier/staticfiles/; }
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
sudo ln -s /etc/nginx/sites-available/django /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

Visit: `http://<EC2_PUBLIC_IP>/` ✅

---

## 7) MongoDB option (official, recommended if you really need Mongo) 🍃

**Mongo + Django** now has an **official “Django MongoDB Backend”** that maps the Django ORM to MongoDB and tracks Django/Python versions (e.g., backend **5.2** for Django **5.2**).

**Install (Pipenv):**

```bash
pipenv install "django-mongodb-backend==5.2.*" "pymongo>=4.7"
```

**Adjust `app/settings.py` (important differences):**

```python
# Use ObjectId for default keys
DEFAULT_AUTO_FIELD = "django_mongodb_backend.fields.ObjectIdAutoField"

DATABASES = {
    "default": {
        "ENGINE": "django_mongodb_backend",
        "HOST": "mongodb://localhost:27017",  # or Atlas mongodb+srv URI
        "NAME": "djapp",
    }
}

# For embedded models later you may need routers
# DATABASE_ROUTERS = ["django_mongodb_backend.routers.MongoRouter"]
```

**Contrib apps note:** If you keep `admin/auth/contenttypes`, use the official project template:

```bash
django-admin startproject mysite \
  --template https://github.com/mongodb-labs/django-mongodb-project/archive/refs/heads/5.2.x.zip
```

This template sets the correct `DEFAULT_AUTO_FIELD`, `MIGRATION_MODULES`, and AppConfigs for contrib apps.

**Local MongoDB (Docker):**

```bash
docker run --name mongo -p 27017:27017 -d mongo:7
# Then
pipenv run python manage.py migrate
pipenv run python manage.py runserver 0.0.0.0:8000
```

**Atlas (hosted):**

* Create a free cluster, get a connection string.
* In `DATABASES["default"]["HOST"]`, paste your `mongodb+srv://...` URI.
* `ALLOWED_HOSTS=<EC2_PUBLIC_IP>,<your-domain>` in `.env`.

**EC2 deploy with Mongo:**

* Skip Postgres install (Step 6C).
* Ensure settings use Mongo URI.
* Everything else (Pipenv, Gunicorn, Nginx) is identical.

---

## 8) Is **Djongo** possible with MongoDB? 🤔

**Short answer:** Yes, but use with caution.

* **Djongo** lets you use Django ORM on MongoDB, but historically it has version‑pinning issues with newer Django/PyMongo; many teams report breakages and workarounds.
* There’s a `djongo5` package claiming Django 5 support, but it’s **not** the official backend.
* **Official path today:** **Django MongoDB Backend** (by MongoDB Python team) with explicit compatibility matrices (e.g., backend 5.2 for Django 5.2). If you truly need Mongo with Django ORM semantics, **prefer this**.

---

## 9) Quick API tests 🧪

```bash
# List
curl http://127.0.0.1:8000/api/items/

# Create
curl -X POST http://127.0.0.1:8000/api/items/create/ \
  -H 'Content-Type: application/json' -d '{"title":"Buy milk"}'
```

---

## TL;DR for you (DevSecOps view) 🛡️

* **Default:** Django + **Postgres** (stable, simplest).
* **If Mongo needed:** use **Django MongoDB Backend** (official), not Djongo, unless you’ve validated versions.
* Keep **Pipenv** everywhere; on EC2 use **systemd** with `pipenv run gunicorn`.

**Done!** 🚀 You’ve got a clean Pipenv‑based Django 3‑tier guide with Postgres first and a modern MongoDB path.

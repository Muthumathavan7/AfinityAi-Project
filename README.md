# AfinityAi Project

**Luxury conversational-AI platform** — Django 5.2 backend + Bootstrap 5 /
Tailwind CSS luxury-corporate frontend (`#EEC887` champagne gold +
`hsl(40, 20%, 96%)` cream, charcoal `#1C1917`, Playfair Display × Inter).

---

## 📁 Project structure

```
AfinityAi-Project/
├── Client_app/              Main Django app (views, models, urls, templates)
│   ├── templates/           🎨 Redesigned luxury HTML templates
│   │   ├── base.html        Tailwind + Bootstrap + theme loader
│   │   ├── nav.html         Dark/gold responsive sidebar
│   │   ├── auth-login.html  Split-screen luxury login
│   │   ├── index.html       Dashboard
│   │   ├── ai-calling.html  Outbound campaign form
│   │   ├── call-history.html / inbound_call.html / widget.html
│   │   ├── clients.html / admin_tenant.html / admin_branch.html
│   │   ├── crm_dashboard.html / hubspot_config.html
│   │   ├── assistant_list.html / Assistant.html
│   │   ├── widgetconfiguration.html / loader.html
│   │   └── ...
│   └── static/
│       ├── afinity-theme.css   🎨 Luxury theme overrides
│       └── style.css           Legacy styles (kept for JS compatibility)
├── Dubai_Client/            Django project settings / urls / wsgi
├── landing/                 Standalone landing page
├── manage.py                Django CLI entry
├── requirement.txt          Python dependencies
├── .env                     Environment variables (Twilio, ElevenLabs, HubSpot…)
├── REDESIGN_NOTES.md        UI redesign integration guide
└── README.md                This file
```

---

## 🚀 Run locally

```bash
# 1) clone
git clone https://github.com/Muthumathavan7/AfinityAi-Project-New.git
cd AfinityAi-Project-New

# 2) create virtual environment
python3 -m venv venv
source venv/bin/activate           # on Windows: venv\Scripts\activate

# 3) install dependencies
pip install -r requirement.txt
pip install django djangorestframework drf-yasg django-cors-headers \
            openpyxl postmarker hubspot-api-client gunicorn

# 4) configure .env (Twilio / ElevenLabs / HubSpot — see .env template)

# 5) initialise database
python manage.py migrate

# 6) create a superuser (optional)
python manage.py createsuperuser

# 7) run dev server
python manage.py runserver 0.0.0.0:8000
```

Open `http://localhost:8000/login` — the luxury login page will render.

---

## 🌐 Deploy to production (Ubuntu VPS)

### Quick path — Gunicorn + Nginx

```bash
# on server
git clone https://github.com/Muthumathavan7/AfinityAi-Project-New.git
cd AfinityAi-Project-New
python3 -m venv venv && source venv/bin/activate
pip install -r requirement.txt gunicorn
python manage.py migrate
python manage.py collectstatic --noinput

# start gunicorn
gunicorn Dubai_Client.wsgi:application --bind 127.0.0.1:8000 --workers 3
```

Then add a **systemd service** + **Nginx reverse proxy** — full config lives
in `REDESIGN_NOTES.md`.

### Update after every push

```bash
git pull origin main
pip install -r requirement.txt
python manage.py migrate
python manage.py collectstatic --noinput
sudo systemctl restart afinity
```

---

## 🎨 Redesign reference

- **Primary**: `#EEC887` (champagne gold)
- **Secondary**: `hsl(40, 20%, 96%)` (soft cream)
- **Ink**: `#1C1917`
- **Fonts**: Playfair Display (display) + Inter (body)
- All 15+ templates follow a consistent gold-accent, luxury-corporate pattern
- Fully responsive (mobile hamburger drawer, adaptive grids)
- Bootstrap 5 JS preserved for modals / dropdowns

Full integration notes: [`REDESIGN_NOTES.md`](./REDESIGN_NOTES.md)

---

## 🔌 Stack

| Layer | Tech |
|---|---|
| Web framework | Django 5.2 |
| Database | SQLite (dev) / PostgreSQL (prod recommended) |
| Templates | Django templates + Tailwind CDN + Bootstrap 5 |
| JS | Vanilla + Bootstrap bundle |
| Voice AI | ElevenLabs |
| Telephony | Twilio |
| CRM | HubSpot |
| Email | Postmark |

---

## 📜 License

© 2026 Afinity AI. All rights reserved.

# AfinityAi Project — Luxury UI Redesign

## Problem Statement
Redesign the existing Django + Bootstrap frontend of the AfinityAi Project
(https://github.com/Muthumathavan7/AfinityAi-Project.git) into a modern,
luxury + corporate experience using Tailwind CSS — without touching any
backend logic (forms, auth, routing, API calls must remain intact).

## Design System (applied)
- **Primary**: `#EEC887` (champagne gold)
- **Secondary**: `hsl(40, 20%, 96%)` (soft cream)
- **Ink / Charcoal**: `#1C1917` (luxury contrast)
- **Fonts**: `Playfair Display` (display) + `Inter` (body) — randomised luxury pairing
- **Style**: Soft minimal SaaS × luxury corporate; generous spacing, subtle gold glows, dashed dividers with uppercase tracking, serif headlines

## Architecture (unchanged)
- Django 5.2 backend + SQLite
- Existing APIs: `/login`, `/home`, `/ai_form`, `/call_history`, `/inboundcall_loc`, `/widget_calls_loc`, `/client`, `/branch`, `/assistant_list`, `/assistant`, `/crm/`, `/hubspot_config`, `/widget_configuration/<id>` all preserved
- Template engine: Django `{% load static %}`, `{% csrf_token %}`, `{% url %}`, `{% for %}` all preserved
- JS: Bootstrap 5 bundle kept for modal / dropdown functionality; Tailwind CDN layered for utilities

## Files Changed (in `/app/afinity_repo/`)
### Created
- `Client_app/static/afinity-theme.css` — ~380 lines global luxury theme overriding Bootstrap

### Rewritten (Tailwind + luxury theme)
- `Client_app/templates/base.html` — loads Tailwind CDN, theme CSS, fonts, sidebar include
- `Client_app/templates/nav.html` — dark/gold responsive sidebar with mobile drawer + auto-active states
- `Client_app/templates/auth-login.html` — split-screen luxury login with brand stats
- `Client_app/templates/index.html` — dashboard (overview, stat cards, recent activity)
- `Client_app/templates/ai-calling.html` — outbound campaign composer with luxury dropzone
- `Client_app/templates/call-history.html` — outbound history with filters + modal
- `Client_app/templates/inbound_call.html` — inbound history
- `Client_app/templates/widget.html` — widget call history
- `Client_app/templates/crm_dashboard.html` — unified CRM leads table
- `Client_app/templates/hubspot_config.html` — integration config split layout
- `Client_app/templates/assistant_list.html` — assistant roster cards
- `Client_app/templates/Assistant.html` — create-assistant form + voice picker
- `Client_app/templates/widgetconfiguration.html` — embed-code generator
- `Client_app/templates/loader.html` — animated AI-orb loader

### Surgically updated (page heading + style cleanup, body/forms intact)
- `Client_app/templates/admin_tenant.html`
- `Client_app/templates/admin_branch.html`
- `Client_app/templates/clients.html`

## Verified (screenshots captured)
- `/login` — luxury split screen ✅
- `/home` — dashboard with gold-accent stat cards ✅
- `/ai_form` — AI calling campaign form ✅
- `/client` (Tenant) — refined table + charcoal CTA ✅
- `/assistant_list` — polished empty state with gold robot ✅
- Django `python manage.py check` — passes ✅
- Login flow works (admin / admin123 seeded for preview only) ✅
- CSS load order: legacy `style.css` → `afinity-theme.css` so the theme wins all overrides ✅

## Preserved functionality
- All `form` action URLs, `name` attributes, `id`s, `{% csrf_token %}`, `{% url %}`
- All JS functions (fetchCalls, viewCallDetails, copyCode, selectVoice, etc.)
- Bootstrap modals (`new bootstrap.Modal(...)`) continue to work
- Active sidebar item auto-detected from URL

## Next Action Items
- P0 — Final user QA pass on admin_tenant, admin_branch, clients (large form modals)
  after pushing; the theme overrides will style them consistently, but any
  inline colour literals (e.g. `#4a7cff`) inside modals may need replacement.
- P1 — Replace demo avatar in dashboard header with real `request.user` profile image
- P1 — Add breadcrumb coverage on remaining pages (widget, assistant_list, widgetconfiguration)
- P2 — Extract theme into compiled Tailwind build (drop CDN) for production

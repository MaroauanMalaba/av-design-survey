# Design Fragebogen — Deploy-Anleitung

## Was du hast

- `index.html` — Standalone-Form, 30 Fragen, sieht clean aus
- Backend-Endpoint `/api/design-questionnaire` auf deinem AV-GmbH-Backend
- Email-Versand via Resend (sobald API-Key da ist)

## Deploy auf Hostinger Subdomain (5 Min)

### Variante A: Subdomain auf bestehender Domain anlegen

1. **hPanel öffnen → Domains → Subdomains**
2. Neue Subdomain: `design.deinedomain.at` (z.B. `design.hisocial.at` oder `design.av-gmbh.at`)
3. Hostinger erstellt einen Ordner wie `/domains/deinedomain.at/public_html/design/`
4. **File Manager öffnen → in den Subdomain-Ordner navigieren → `index.html` hochladen**
5. Fertig — `https://design.deinedomain.at` ist live

### Variante B: Nur ein Unterordner (kein Subdomain-Setup nötig)

1. File Manager → `public_html/design/` Ordner erstellen
2. `index.html` reinladen
3. Erreichbar unter `deinedomain.at/design/`

## Backend-URL einstellen

Die Form versucht standardmäßig `http://localhost:3000/api/design-questionnaire` — das geht nur lokal.

**Vor Upload anpassen:** Öffne `index.html`, suche nach `QUESTIONNAIRE_API_URL` und füge oben im `<script>`-Block hinzu:

```js
window.QUESTIONNAIRE_API_URL = 'https://api.deinedomain.at/api/design-questionnaire';
```

Wo `api.deinedomain.at` deine Backend-URL ist (sobald wir auf VPS deployed haben).

**Vorerst (Backend noch lokal):** Funktioniert nur wenn die Tester im selben Netzwerk sind ODER via ngrok/Cloudflare Tunnel.

**Quick-Fix für jetzt — ngrok-Tunnel zum lokalen Backend:**
```bash
ngrok http 3000
# Kopier die HTTPS-URL, z.B. https://abc123.ngrok-free.app
# Setze in index.html:
window.QUESTIONNAIRE_API_URL = 'https://abc123.ngrok-free.app/api/design-questionnaire';
```

## Email-Benachrichtigung via Resend

Damit du Mails kriegst sobald jemand absendet:

1. Account erstellen auf [resend.com](https://resend.com)
2. API-Key generieren
3. Domain verifizieren (oder kostenloses `resend.dev` Test-Sender)
4. In `backend/.env` setzen:
   ```
   RESEND_API_KEY=re_xxxxxxxxxxxx
   RESEND_FROM=questionnaire@deinedomain.at
   NOTIFY_EMAIL=office@hisocial.at
   ```
5. Backend neu starten — fertig. Jede Submission triggert eine schön formatierte Mail an dich.

**Ohne Resend:** Submissions landen trotzdem in der DB + als JSON-Datei in `backend/design-submissions/`. Kein Email, aber alles gespeichert.

## Submissions ansehen

```bash
# Im Browser (mit Admin-Auth)
http://localhost:3000/api/design-questionnaire

# Oder direkt im Filesystem
ls ~/Projects/AV_GmbH/backend/design-submissions/
cat ~/Projects/AV_GmbH/backend/design-submissions/*.json
```

## Wenn jemand ausgefüllt hat — Kira sagt Bescheid

Sobald du die Submissions hast, schick mir einfach den Namen → ich les sie aus der DB und passe das CRM-Design entsprechend an.

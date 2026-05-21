# Abiball 2026 — Tischreservierungssystem

Vollständiges Reservierungssystem mit Flask-Backend, SQLite-Datenbank, PDF-Ticketerstellung und E-Mail-Versand.

## Projektstruktur

```
abiball/
├── app.py              ← Flask-Backend (API + PDF + E-Mail)
├── static/
│   └── index.html      ← Frontend (responsiv)
├── db/
│   └── abiball.db      ← SQLite (wird automatisch erstellt)
└── README.md
```

## Schnellstart

### 1. Abhängigkeiten installieren
```bash
pip install flask reportlab
```

### 2. Konfiguration anpassen (app.py, Klasse Config)
```python
ADMIN_TOKEN    = "AbiBall2026"
EVENT_NAME     = "Abiball 2026"
SCHOOL_NAME    = "Karl-Rehbein-Schule, Hanau"
EVENT_DATE     = "Freitag, 19 Juni 2026"
EVENT_TIME     = "17:00 Uhr"
EVENT_LOCATION = "Congress Park Hanau"
```

### 3. E-Mail aktivieren (optional)
```bash
export SMTP_HOST=smtp.gmail.com
export SMTP_PORT=587
export SMTP_USER=krs.abivegas26@gmail.com
export SMTP_PASS=oqfsanxdanzcntkd
export SEND_EMAILS=true
```
> Gmail App-Passwort: Google-Konto → Sicherheit → 2FA → App-Passwörter

### 4. Starten
```bash
python3 app.py
```
Jetzt unter **http://localhost:5000** erreichbar.

---

## Features
- Responsive Design (Mobil / Tablet / PC)
- 12 Tische mit individueller Kapazität
- Doppelte E-Mails werden blockiert
- Doppelte Namen werden blockiert (Groß-/Kleinschreibung ignoriert)
- Elegante PDF-Tickets mit ReportLab
- E-Mail-Versand mit PDF-Anhang (SMTP)
- PDF direkt im Browser herunterladen
- Admin-Panel mit Token-Schutz
- SQLite-Datenbank (kein separater DB-Server nötig)

## API-Endpunkte

| Methode | URL | Beschreibung |
|---------|-----|-------------|
| GET | `/api/tables` | Tische mit Verfügbarkeit |
| POST | `/api/reserve` | Neue Reservierung |
| GET | `/api/reservation/:id/pdf` | PDF herunterladen |
| GET | `/api/admin/stats` | Statistiken (Admin) |
| GET | `/api/admin/reservations` | Alle Reservierungen (Admin) |
| DELETE | `/api/admin/reservations/:id` | Löschen (Admin) |

Admin-Header: `X-Admin-Token: <token>`

## Produktion (Deployment)
```bash
pip install gunicorn
gunicorn -w 2 -b 0.0.0.0:5000 app:app
```
Empfohlen: nginx als Reverse Proxy vor gunicorn, mit HTTPS (Let's Encrypt).

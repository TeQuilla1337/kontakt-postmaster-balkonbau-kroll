# T-Online Postmaster Kontaktseite (Vercel)

Dieses Projekt ist eine **minimalistische Kontakt-/Impressum-Seite**, um die Anforderungen aus der Telekom/T‑Online Postmaster-FAQ (Abschnitt 4.1) zu erfüllen.

## Inhalt
- `index.html` – Kontaktseite inkl. Postmaster-Adresse
- `/.well-known/security.txt` – Sicherheitskontakt
- `robots.txt` – verhindert Indexierung
- `vercel.json` – einfache Security-Header

## Deployment (Vercel)
Option A: **Git**
1. Ordner in ein Git-Repo legen (GitHub/Gitea/etc.)
2. In Vercel: **New Project** → Repo auswählen
3. Framework: **Other**
4. Deploy

Option B: **Vercel CLI**
```bash
npm i -g vercel
vercel login
vercel
```
Framework: **Other**

## Nach dem Deploy
- Stelle sicher, dass `https://balkonbau-kroll.de` erreichbar ist
- Die Seite muss eine **direkte Kontaktmöglichkeit** enthalten (postmaster@…)

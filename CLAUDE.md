# Finevelo: Anleitung für Claude

Englischsprachiges Magazin über High-End-Fahrräder, live unter https://www.finevelo.com. Antworte dem Team auf Deutsch (oder in der Sprache, in der es schreibt). Die Seite selbst ist englisch, Code-Kommentare auch.

**Dieses Repository ist öffentlich.** Alles, was du committest, kann jeder lesen, auch in der Historie.

## Feste Regeln

1. **Anonymität.** Keine Klarnamen, privaten E-Mail-Adressen oder lokalen Pfade ins Repository. Ausnahme: die Pflichtangaben in `src/pages/impressum.astro` und `src/pages/privacy.astro`. Committet wird nur als Finevelo (siehe „Einrichten“).
2. **Keine Geheimnisse** ins Repository oder in den Chat: GitHub-Token, Claude-API-Schlüssel, Supabase Secret-/service_role-Schlüssel, Passwörter. Öffentlich sein dürfen nur die Werte in `src/admin/supabase.config.js`.
3. **Erst fragen**, bevor du den Vorschau-Modus (`STAGING`) abschaltest, Git-Historie umschreibst, etwas löschst, Kosten auslöst oder Nachrichten an Dritte schickst.
4. **Fakten nur mit Quelle.** Fehlt eine Zahl, steht dort „TBC“. Herstellergewichte sind „claimed“. Keine Testurteile über Produkte, die niemand von uns gefahren ist.
5. **Bilder nur mit klarer Lizenz** (Regeln und Nachweise in `README.md` → Bilder).
6. **Interessenkonflikt:** Der Geschäftsführer der Betreiberfirma leitet auch NonPlus Components. Jede Erwähnung braucht den Hinweis (`disclosure` im Frontmatter). Der Agent schreibt nicht über NonPlus.
7. **Händlerverzeichnis:** keine Großmarktketten (z. B. Fahrrad XXL, Zweirad Stadler).
8. **Kein Newsletter** und keine Adresssammlung, bis das Team es ausdrücklich will. Dann mit Anbieter, Double-Opt-in und angepasster Datenschutzerklärung.
9. **Datenschutz mitpflegen:** Kein Tracking durch Dritte, keine Cookies. Jede neue Datenverarbeitung gehört in `src/pages/privacy.astro`.
10. **Gestaltung:** Oberflächen im Finevelo-Design bauen. Vor fertigen Standard-Tools erst fragen.

## Einrichten

Voraussetzungen: Git, Node 22 oder neuer, optional die GitHub-CLI `gh`.

```bash
npm install
```

Identität für dieses Repository setzen (vor dem ersten Commit):

```bash
git config user.name "Finevelo" && git config user.email "346217738+finevelo@users.noreply.github.com"
```

Zum Pushen braucht das eigene GitHub-Konto eine Einladung als Collaborator. GitHub zeigt öffentlich, welches Konto gepusht hat, deshalb ein neutrales Konto ohne Klarnamen verwenden.

```bash
npm run dev
```

Seite: http://localhost:4321 · Backend: http://localhost:4321/admin/

Achtung: Das Backend schreibt auch lokal in das **echte** Repository auf GitHub. Auf localhost funktioniert die Anmeldung mit Passwort; Login-Links führen nur zu den in Supabase eingetragenen Adressen.

## Arbeitsweise

- Der Agent und das Backend committen direkt auf `main`. **Vor jeder Arbeit und vor jedem Push `git pull --rebase`.**
- Vor dem Push `npm run build`. Das Frontmatter wird gegen `src/content.config.ts` geprüft.
- Jeder Push auf `main` veröffentlicht die Seite (`.github/workflows/pages.yml`). Danach den Lauf prüfen und die Änderung live ansehen.
- Nur die eigenen Dateien stagen, kein blindes `git add -A`.

## Aufbau

| Dienst | Wofür |
|---|---|
| GitHub Pages + Actions | Hosting, Deploy, Agent-Läufe (`agent.yml`), täglicher Supabase-Ping (`keepalive.yml`) |
| Supabase (Frankfurt) | Login fürs Backend, Funktionen `github` und `track`, Analytics-Datenbank |
| united-domains | Domain und DNS. MX- und SPF-Einträge für E-Mail nicht anfassen |
| Anthropic API | Agent. Schlüssel als GitHub-Secret `ANTHROPIC_API_KEY` (im Backend unter „Agent“ eintragen) |

Verzeichnisstruktur und Datenmodelle: `README.md`.

### Backend (`src/admin/`, `src/pages/admin/`)

Übersicht, Artikel, Quellen & Firmen, Agent, Analytics. Anmeldung über Supabase (E-Mail + Passwort, Login-Link, Passwort vergessen). Notfall-Zugang mit einem Fine-grained-Token. Bike-Datenbank und Guides laufen über Sveltia unter `/admin/cms/` (GitHub-Token nötig).

### Agent (`scripts/agent/`)

Ablauf in `README.md` → „Backend und Agent“. Nicht aufweichen:
- Magazine sind nur Tipp-Quellen (Feed-Überschrift und Teaser), geschrieben wird aus Herstellerquellen.
- robots.txt, KI-Sperren, TDM-Vorbehalte und `noai` werden respektiert (`fetch.mjs`).
- Kopier-Check (`copycheck.mjs`) bleibt Pflicht.
- Alles wird Entwurf. Veröffentlicht wird nur von Menschen.

Redaktionsregeln: `prompts.mjs`. Zeitplan: `config/agent.json`. Quellen: `config/sources.json`. Gedächtnis: `config/agent-state.json`. Echte Testläufe kosten API-Guthaben.

### Supabase

Änderungen unter `supabase/` werden **nicht** automatisch ausgerollt.
- Funktionen im Dashboard unter Edge Functions → Code-Editor einfügen und deployen.
- `github`: Secrets `GITHUB_TOKEN` (Fine-grained, nur dieses Repo; Contents, Actions, Secrets: Read and write) und `ALLOWED_EMAILS`.
- `track`: „Verify JWT“ ausgeschaltet.
- `analytics.sql`: im SQL Editor ausführen. Zugriff auf die Zahlen steuert die Tabelle `fv_admins`.

Neue Person fürs Backend: Nutzer unter Authentication anlegen, Adresse in `ALLOWED_EMAILS` ergänzen, für Analytics zusätzlich in `fv_admins` eintragen (Adressen nur in Supabase, nicht im Repository).

## Stand und offene Punkte

Die Seite läuft im **Vorschau-Modus** (`STAGING: '1'` in `pages.yml`): noindex, robots.txt sperrt alle Crawler. Abschalten ist der Launch und braucht ein ausdrückliches Go.

Vor dem Launch:
- Entwürfe im Backend prüfen und freigeben
- Rechtscheck durch eine Medienkanzlei (Impressum, Datenschutz, Agent)
- Titelbilder über Presseportale der Marken
- Mehr Tipp-Quellen und eine größere Bike-Datenbank, damit dem Agenten die Themen nicht ausgehen

Nach dem Launch: Google Search Console mit Sitemap, Bing Webmaster Tools, Social-Profile.

Diese Liste aktuell halten, wenn sich etwas erledigt.

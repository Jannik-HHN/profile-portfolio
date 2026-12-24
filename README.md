# Jannik Faas — Developer Portfolio

Interaktive Portfolio-Website im Stil einer IDE (VS-Code-Look) mit Boot-Screen, Terminal, Command Palette, interaktiven Projekt-Demos und Easter Eggs.

- **Eine einzige Datei:** [`index.html`](index.html) enthält HTML, CSS und JS (kein Build, kein Framework, keine Dependencies).
- **Medien extern:** Projektbilder und das Demo-Video liegen in [`assets/projects/`](assets/projects/) und werden relativ eingebunden.
- **Muss lokal per Doppelklick (`file://`) funktionieren.** Deshalb: keine `fetch()`-Aufrufe, keine ES-Module, kein Server nötig. Einzige externe Ressource sind Google Fonts (optional, Fallback-Fonts greifen offline).
- Zum Veröffentlichen immer `index.html` **und** `assets/` zusammen hochladen.

---

## Inhaltliche Regeln (wichtig!)

Diese Entscheidungen hat Jannik explizit getroffen – bei Änderungen beibehalten:

1. **Simulationen als solche kennzeichnen.** Die GitLab-Pipeline ist eine *simulierte* Wiedergabe – Texte dürfen nicht suggerieren, dass echt auf AWS deployt wird.
2. **Ehrliche Zahlen in „About me“:** „6+ years building software“ (berechnet ab Praktikum 09/2020), „3 companies“ (Bosch, ETAS, Hitachi Rail), „2 degrees“, „30+ technologies“ (aus `SKILLS` berechnet). Nicht übertreiben.
3. Sprache der Website: **Englisch**. (Kommunikation mit Jannik: Deutsch.)

---

## Dateistruktur

```
profile-card/
├── index.html              ← die Website (≈ 1800 Zeilen, ≈ 186 KB inkl. Base64-Profilbild)
├── README.md               ← diese Datei
└── assets/projects/
    ├── rts-*.webp          ← Soil-Moisture-Robot: hero, snow-1/2, sensor, arm, build-1/2/3, wiring, terminal
    ├── cc-website.webp     ← Poster des Cloud-Videos
    └── cc-demo.mp4         ← Demo-Video Video-Streaming-Plattform (28 MB)
```

Das **Profilbild** ist als Base64-`data:image` direkt in `index.html` eingebettet (im Hero, `.avatar`, ca. Zeile 554). Diese Zeile ist extrem lang – beim Lesen/Grep `cut -c1-200` o. ä. verwenden.

Bilder wurden als WebP (≈ 1400 px Breite, Qualität ~82) optimiert. Neue Bilder ebenfalls als WebP in `assets/projects/` ablegen.

---

## Aufbau von `index.html`

Die Datei ist in drei Blöcke gegliedert. **Am besten über die Kommentar-Marker navigieren** (Zeilennummern verschieben sich):

### 1. CSS (`<style>`, ganz oben)

| Marker | Inhalt |
|---|---|
| `:root{` | Farb-Variablen (`--accent`, `--accent2`, `--bg`, …), Fonts. Darunter `body[data-theme="…"]` für die Themes dracula / ocean / sunset (Default = github) |
| `/* ---------- Boot screen ---------- */` | Boot-Animation |
| `/* ---------- Title bar / tabs ---------- */` | Sticky Header mit Datei-Tabs |
| `Hero`, `Stats`, `About`, `Experience (git log)`, `Skills`, `Education`, `Terminal`, `Contact`, `Status bar`, `Command palette`, `Toast` | jeweilige Sektion |
| `/* ---------- Projects ---------- */` | alles zu Featured Projects (Repo-Karten, Robot-Simulator, BT-Terminal, Gauge, Arm-SVG, AWS-Diagramm, DynamoDB-Tabelle, CI-Pipeline `.glp`/`.job`, Terraform-Explorer `.tf-*`, Galerie `.gal`/`.shot`, Lightbox, Achievements-Popup, Avatar-Pips/-Bubble, Schnee/Zug/Frosch) |
| `/* ---------- Responsive ---------- */` | Breakpoints ≤ 980 px und ≤ 640 px |

### 2. HTML (`<body>`)

Reihenfolge der Sektionen (`<!-- ============ NAME ============ -->`):

| Sektion (`id`) | Nr. | Inhalt | Dynamisch befüllt durch |
|---|---|---|---|
| `#boot` | – | Boot-Screen (nur 1× pro Session) | `boot()` |
| `header` / `#tabs` | – | Tabs `index.ts`, `about.md`, …; `data-target` = Sektions-id | Scrollspy |
| `#home` | – | Hero: Name, Typewriter-Rolle, Avatar, `developer.ts`-Codeblock (`#codeblock`, `#yrsCode`) | `typer()` |
| `#about` | 01 | Stats (`data-count`), Fließtext, `journey.txt` | `countUp()` |
| `#experience` | 02 | `git log`-Timeline + Filter-Chips | `renderExperience()` aus `EXPERIENCE` |
| `#projects` | 03 | Featured Projects (siehe unten) | diverse IIFEs |
| `#skills` | 04 | `skills.yml` | aus `SKILLS` |
| `#education` | 05 | `education.json`-Karten | aus `EDUCATION` |
| `#terminal` | 06 | interaktive Shell | `COMMANDS` |
| `#contact` | 07 | Kontakt-Buttons | `contact()` aus `CONFIG` |
| footer / Statusbar | – | Branch, Position, Theme, Uhr, 🏆 `#sbAch` | – |
| `#palette` | – | Command Palette (Ctrl/Cmd + K) | `PAL` |

Wird eine Sektion hinzugefügt: Tab in `#tabs`, Sektionsnummer (`.num`) der folgenden Sektionen anpassen, ggf. `FILES` im Terminal und Palette ergänzen.

#### Featured Projects (`#projects`)

- Repo-Karten oben: `<button class="repo" data-p="robot|cloud">` → schalten Panels `#proj-robot` / `#proj-cloud` um (`openProject(id, scroll)`).
- **`#proj-robot` – Soil Moisture Robot „Devastator“** (Arduino C++, Fusion360, 2023/24):
  - Hero-Foto, Beschreibung, Fakten.
  - `#remoteWin`: Canvas-Simulator `#field` in `#fieldWrap` (fokussierbar; WASD/Pfeile fahren, Q/E Arm, M messen, Space stopp) + Nachbau „Serial Bluetooth Terminal“ (`#btLog`, Buttons `.btpad button[data-c]`).
  - Feuchte-Gauge (`#gNeedle`, `#gVal`, `#gTxt`) mit Schwellen: **< 370 Wasser, 370–600 feucht, 600–1000 trocken, > 1000 „Not in Soil“**.
  - Arm-Seitenansicht `#armSvg` (Servo-Winkel 80→160 und 0→80) + Code-Snippet.
  - Lessons Learned, Galerie `#gal-robot` (`.shot[data-src]`, optional Klassen `dark`/`contain`).
- **`#proj-cloud` – Video Streaming Platform on AWS** (2023):
  - Video `assets/projects/cc-demo.mp4` (Poster `cc-website.webp`).
  - Interaktives AWS-Diagramm `#awsSvg` mit Flow-Buttons `#flowBtns` (Browse, Sign in, Watch, Upload) und Schrittliste `#flowSteps`.
  - DynamoDB-Tabelle `#ddbBody` (Daten im JS-Array `DDB`, Zeilen klickbar → Easter Eggs).
  - **CI/CD-Pipeline** `#ciWin` / `#pipeline` / `#ciRun` / `#ciStatus` / `#ciLog`: Stages validate (fmt, validate) → test (kics-iac-sast, pytest) → build (terraform plan) → deploy (manuell) → cleanup/destroy (manuell). Basierend auf dem echten `.gitlab-ci.yml` des Projekts.
  - **Terraform-Explorer** `#tfWin` (`#tfTree` Dateibaum, `#tfCode` Code) + Kernpunkte; Lessons Learned.
  - Quelle der Inhalte: Ordner „Cloud Computing“ (README des Projekts). Nur `variables.tf`, `s3_bucket_frontend.tf` und Bucket-Namen (`cc-sem-frontend`, `cc-sem-videos`) sind wörtlich belegt, der Rest ist aus der README-Beschreibung rekonstruiert.

### 3. JavaScript (`<script>`, ganz unten, ein einziger Block)

Marker `/* ===================== NAME ===================== */`, in dieser Reihenfolge:

| Block | Wichtiges |
|---|---|
| **CONFIG** | `email`, `linkedin`, `github` – **noch leer**; leere Einträge werden ausgeblendet. |
| **DATA** | `EXPERIENCE` (Lebenslauf; Felder: `id, hash, head/branch/tag, logo, title, company, type, start, end, location, mode, summary, tags, details`), `EDUCATION`, `SKILLS`. **Inhalte des Lebenslaufs hier ändern, nicht im HTML.** |
| HELPERS | `$`, `$$`, `fmt`, `dur`, `monthsBetween`, `yearsInTech` (ab `"2020-09"`), `esc`, `toast(msg)`, `reduced` (prefers-reduced-motion) |
| BOOT | überspringt, wenn `sessionStorage.booted` gesetzt |
| BACKGROUND PARTICLES, CURSOR GLOW + TILT, TYPEWRITER | Deko; Typewriter-Rollen im Array `roles` in `typer()` |
| EXPERIENCE | `renderExperience()`, Firmenlogos (`BOSCH_SVG` etc.), `FILTERS` + `setFilter()` |
| SKILLS / EDUCATION / CONTACT | Rendering |
| REVEAL + COUNTERS | IntersectionObserver; `countUp()` – `data-count="yrs"` → `yearsInTech`, `"tech"` → Anzahl Skills (auf 5 abgerundet), sonst Zahl |
| NAV / SCROLLSPY / STATUS | Tabs; **Tab-Leiste per Container-`scrollTo` scrollen, nicht `scrollIntoView`** (sonst springt die Seite) |
| THEMES | `THEMES = ["github","dracula","ocean","sunset"]`, `setTheme()` (wird später für Achievement-Tracking gewrappt) |
| TERMINAL | `FILES` (für `cat`), `COMMANDS` (Objekt: Befehlsname → Funktion, gibt HTML-String zurück), `runCmd()`. Neue Befehle hier ergänzen **und** in der `help`-Ausgabe auflisten. |
| MATRIX EASTER EGG | `startMatrix()`, Konami-Code |
| COMMAND PALETTE | `PAL`-Array (`{ic, label, hint, run}`) |
| ACHIEVEMENTS | `ACH` (Key → `[emoji, title, desc]`), `unlock(key)`, Persistenz in `localStorage.ach`; Statusbar `🏆 x/N` öffnet `secrets` |
| PROJECT TABS | `openProject(id, scroll)` |
| ROBOT SIMULATOR | `robot`-IIFE: Welt 800×450 (Breite dynamisch), `patches` (Wasser-/Feuchtezonen), `cmd()`, `log()` (max. 60 Zeilen), Messlogik; Fahren gesperrt, wenn Arm unten |
| AWS ARCHITECTURE | Knoten `N`, Kanten `E`, `FLOWS`; `window.playAwsFlow(i)`; `DDB`-Array + Klick-Eggs |
| LIGHTBOX | gilt für alle `.shot[data-src]`, pro Projekt gruppiert; Pfeiltasten/Esc |
| GITLAB CI PIPELINE (cloud) | `GL` = `[stage, [[job, [logzeilen], "manual"?]]]`; Zustände `ciState` idle → deployable → deployed; `runPipeline()`, `runManual("deploy"/"destroy")` |
| TERRAFORM EXPLORER | `TF` (Dateiname → vorformatiertes HTML), `TF_ORDER` (Reihenfolge im Baum, `"dir/"` = Ordner), `showTf()` |
| MORE EASTER EGGS | `sl()`, `frog()`, `letItSnow()`, Tastenpuffer `keyBuf`, Avatar-Klick-Secret (`AV_MSG`, `avBubble`, `avPips`), Konsolen-Gruß |

Funktionen wie `openProject`, `runPipeline`, `sl`, `letItSnow`, `frog` sind Funktionsdeklarationen am Ende und werden durch Hoisting schon in `COMMANDS`/`PAL` weiter oben referenziert.

---

## Easter Eggs & Achievements (aktuell 14)

| Key | Auslöser |
|---|---|
| `konami` | ↑ ↑ ↓ ↓ ← → ← → B A |
| `matrix` | Terminal `matrix` / Palette |
| `sudo` | Terminal `sudo …` |
| `rmrf` | Terminal `rm -rf …` |
| `sl` | Terminal `sl`, irgendwo „choochoo“ tippen (Hitachi-Rail-Zug) |
| `snow` | irgendwo „snow“ tippen / Terminal `snow` |
| `pipeline` | simulierten Deploy-Job ausführen |
| `destroy` | simuliertes `terraform destroy` |
| `poke` | Profilbild 5× klicken (Hover-Hinweis, Sprechblase, 5 Fortschrittspunkte, 3,5 s Zeit zwischen Klicks) |
| `water` | mit dem Robot-Simulator Wasser messen |
| `frog` | DynamoDB-Zeile „Frog chilling his life“ klicken / „frog“ tippen |
| `palette` | Command Palette öffnen |
| `themes` | alle 4 Themes ausprobieren |
| `aws` | alle 4 AWS-Flows abspielen |

Weitere Terminal-Befehle: `help, whoami, about, experience, education, skills, contact, ls, cat, theme, goto, neofetch, projects, open <robot|cloud>, terraform <plan|apply|destroy>, pipeline, ssh devastator, aws s3 ls, curl /movies, secrets/achievements, date, echo, pwd, coffee, hire, git, exit`.

Neues Achievement hinzufügen: Eintrag in `ACH` + an passender Stelle `unlock("key")` aufrufen. Der Zähler passt sich automatisch an.

---

## Typische Änderungen – wo?

| Aufgabe | Stelle |
|---|---|
| Kontakt-Links eintragen | `CONFIG` im Script |
| Job/Station ändern oder hinzufügen | `EXPERIENCE` (+ ggf. `journey.txt` in `#about` und Hero-Text/Chips) |
| Skills | `SKILLS` (beeinflusst auch Zähler „technologies“) |
| Abschlüsse | `EDUCATION` |
| Hero-Text / Rolle / Status-Badge | HTML in `#home`, Rollen im `typer()` |
| About-Text / Stats | HTML in `#about` |
| Neues Projekt | Repo-Karte in `#repos` (`data-p="x"`), Panel `<div class="proj" id="proj-x">`, ggf. `open`-Mapping in `COMMANDS.open`, Palette-Eintrag, `projects`-Ausgabe im Terminal, Bilder in `assets/projects/` |
| Farben / neues Theme | `:root` bzw. `body[data-theme=…]` + `THEMES`-Array |
| Mobile-Layout | `/* ---------- Responsive ---------- */` |

---

## Offene Punkte / TODO

- `CONFIG` (E-Mail, LinkedIn, GitHub) ist leer → Kontaktbereich zeigt als Fallback nur einen Button „Find me on LinkedIn“ (LinkedIn-Personensuche nach „Jannik Faas“).
- Beschreibung der Hitachi-Rail-Stelle ist generisch (`EXPERIENCE[0].summary`).
- Robot-Simulator: Tasten Q/E/M sind Simulator-Steuerung, nicht die echten Firmware-Befehle (aus der Doku belegt sind nur `a` → LEFT, `d` → RIGHT).
- Terraform-Code im Explorer ist teilweise rekonstruiert (siehe oben) – ggf. mit echtem Repo abgleichen.
- Das Video (28 MB) könnte für Hosting komprimiert werden.

---

## Testen

- Einfach `index.html` im Browser öffnen (auch via `file://`).
- Boot-Screen überspringen: beliebige Taste, oder in DevTools `sessionStorage.setItem('booted','1')`. Erneut anzeigen: Palette → „Replay boot sequence“.
- Achievements zurücksetzen: `localStorage.removeItem('ach'); localStorage.removeItem('themesSeen')`.
- Bisher verwendetes automatisiertes Testen: Node-Playwright (Chromium headless) mit `page.addInitScript(() => sessionStorage.setItem('booted','1'))`, Prüfung auf JS-Fehler (`pageerror`/`console.error`) bei 1440 px und 390 px Breite sowie `document.documentElement.scrollWidth` ≤ Viewport (kein horizontales Scrollen). Python-Playwright läuft auf dem Server nicht (fehlende libatomic).
- Schneller Syntax-Check des Scripts:
  ```bash
  python3 -c "import re;s=open('index.html',encoding='utf-8').read();open('/tmp/chk.js','w').write('\n'.join(re.findall(r'<script>([\s\S]*?)</script>',s)))" && node --check /tmp/chk.js && echo OK
  ```

### Bekannte Fallstricke

- `main{overflow-x:clip}` (nicht `hidden`), sonst funktioniert der sticky Header nicht.
- Der Robot-Simulator stoppt Tasten-Events (`stopPropagation`) solange `#fieldWrap` fokussiert ist – globale Shortcuts/Easter-Egg-Tastenpuffer reagieren dort bewusst nicht.
- Emoji/Sonderzeichen in SVG-Text können als leere Kästchen rendern – testen.
- Video funktioniert per `file://` über `<video src>`; keine `fetch`/XHR für lokale Dateien verwenden (CORS-Blockade bei `file://`).

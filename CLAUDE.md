**🔬 Regel: Forschung nur in Kimhub (Klaus 2026-10-31: „einheitlich alles in Kimhub … in den einzelnen Repos soll keine Forschungseinträge sein“):** jeder Forschungseintrag (Sitzungs-Befunde, Messungen, Stunden-Auswertungen, Forschungsnotizen) kommt nach **Kimhub `forschung/messungen/`**; in diesem Repo werden keine Forschungseinträge geführt und keine Forschungsdateien angelegt. Öffentliche Forschungs**aufgaben** stehen in Sage-Protokol.

# CLAUDE.md — Verfassung dieses Repos

Leitfaden für jede Sitzung an SB-KIMTool-Point.

## Sprache & Begriffe

- Doku auf **Deutsch**, Code-Bezeichner auf **Englisch**. Datum `YYYY-MM-DD`.
- Es heißt **„Modell"**, nie „Orakel" — wissenschaftlicher Bezug statt Raten/Mystik.
- „Schablone" heißt **nicht leer**: vorgebaute Module (10/11/12/14, 15) schlummern und
  springen bei Bedarf (Angriff/Sybil/Flut) an.

## Disziplin

- **Kopieren, nicht klonen.** Repo bleibt CLEAN mit eigener Identität. Reife Sage-Module
  kommen später Datei für Datei herüber; kein git-clone, kein Klon von Browser-Live-Elementen.
- **Echte Krypto.** Ed25519/SHA-256 über `node:crypto`. Embedding/Match im Modell
  deterministisch gestubt und klar als Demo markiert.
- **Ehrlichkeit zuerst.** `status.json` zeigt den Real-Anteil. Die Seite **zeigt** einen
  aufgezeichneten Lauf, sie **führt** das Modell nicht live aus. Der Beweis ist `npm test`.
- **Jedes Werkzeug erklärt.** Pflicht: Was · Nutzen · Verwendung · Einbau · Aktiviert-durch
  (in `werkzeugkiste.json` + `docs/WERKZEUGE.md`).
- **Keine** Massenproduktion, **kein** vorgetäuschtes Wissen, **nichts** im Hintergrund vorbauen.

## Quelle der Wahrheit

Echte Konstanten und Modul-Status stammen aus `Sage-Protokol/status.json` und sind in
`sandbox/00_config.js` gespiegelt. Bei Abweichung gilt Sage; hier nachziehen.

## Befehle

```bash
npm run demo   # Modell-Lauf + Bericht + schreibt web/data/run.json
npm test       # headless Smoke-Test (Beweis)
```

## Optik

An Sage angelehnt (dunkel, Karten, Mono-Akzente, Lampen-Status-Leiste „was lebt / was
ist tot"), aber **re-geskinnt** für eine eigene, neutrale Identität. Ähnlichkeit ja,
Verwechslung nein. Funktion immer neu/headless, nie aus dem Browser geklont.

## Branch

Entwicklung auf `claude/<scope>` (z. B. `claude/sbkimtool-founding-TXRdc`).
Ein Commit pro abgegrenzter Aufgabe, semantische Nachricht. Draft-PR mit Test-Plan.

---

# Erprobte Regeln (übernommen aus Sage-Protokol/CLAUDE.md, 2026-05-29)

Sage hat eine bewährte Verfassung. Folgendes ist die für dieses Repo (Node-headless
+ statische Seite) **adaptierte** Übernahme der universellen, getesteten Disziplinen.
Reine Sage-Spezifika (Galaxy-Tab/DeX, `manual_check.html`, `INTERFACES.md`,
Vier-Schichten-Vision, `update_puls_pie.py`) sind bewusst NICHT übernommen.

## Evolutions-Klausel

Diese Regeln binden, **bis neue Evidenz** sie widerlegt. Eine Änderung erfordert
**ausdrückliche Nennung an Klaus** (welche Regel, welche Entdeckung, welcher Vorschlag)
— **niemals stille Workarounds**.

## PR-Workflow (verbindlich)

Vor dem nächsten Bau-Schritt / Brief:

1. Offene PRs **listen** und je als **merge / close / hold** klassifizieren.
2. **Konfliktrisiken** auf geteilten Dateien markieren (`PULS.md`, `status.json`,
   `werkzeugkiste.json`, `web/data/run.json`).
3. **Merge-Reihenfolge** vorschlagen.
4. Immer gegen das **aktuelle `main`** arbeiten, nicht gegen Branch-Erwartungen.
5. Setzt ein Schritt ungemergte PRs voraus, diese **explizit benennen** oder zuerst mergen lassen.

**⚠️ Achtsamkeit: vor dem Bauen die Basis prüfen (wenn sinnvoll, Klaus 2026-06-28).**
Bevor du baust, vergewissere dich — wo es sinnvoll ist —, dass der Arbeits-Branch auf dem
**neuesten Stand** aufsetzt und nicht auf einem **veralteten Branch**: `git fetch origin main`,
dann sicherstellen, dass der Branch den aktuellen `main` (bzw. die richtige Basis) enthält
(z. B. `git reset --hard origin/main`, solange keine eigenen unveröffentlichten Commits
verloren gehen — vorher mit `git log origin/main..HEAD` prüfen). Das ist **nicht immer Pflicht**,
aber besonders wichtig, wenn Arbeit über **mehrere noch nicht gemergte PRs** gestapelt wird —
sonst baust du auf einem alten Stand und „es ändert sich nichts". Im Zweifel kurz prüfen, dann
bauen. Selbstständiges Merken/Bauen/Mergen ist erlaubt — **achtsam** auf die Basis.

Die Sitzung merget ihre **eigenen** PRs selbstständig nach `main`, sobald sie getestet,
abgegrenzt und nicht architektonisch zweifelhaft sind — ohne auf ein Wort zu warten.
**Nicht** bei echtem Zweifel oder wenn Klaus vorher draufschauen will; Klaus' Browser-
Sichttest läuft **nach** dem Merge. Jede Entscheidung wird dokumentiert, ein Widerspruch
besprochen statt abgewartet. Volltext: [NETZWEIT § 1](https://github.com/lausiklauskn-png/Sage-Protokol/blob/main/docs/NETZWEIT.md).

## Test & Ehrlichkeit über den Zustand

- **Headless Smoke-Test** (`npm test`) bestätigt die **Modell-Logik** — das ist unser Beweis.
- Die **statische Seite** ist erst „grün", wenn **Klaus sie im Browser angesehen** hat.
  Solange das aussteht: ehrlich **„ungeprüft, wartet auf Klaus' Browser-Lauf"** schreiben.
- Keine Sitzung markiert sich selbst grün ohne diesen Beleg.
- **Hard-Reload (Ctrl+Shift+R)** nach jedem Pull, sobald Service-Worker/Pages im Spiel sind.

## Sicherheits-Modul-Pflicht

Wer ein Schutz-Modul berührt (10 Reputation / 11 Rate-Limit / 12 Blocklist /
14 Diffusion / 15 Membran / künftige), trägt einen **`ZERTIFIKAT_ASPEKTE`-Eintrag**
ans Listenende in `sandbox/16_siegel.js` (Datum + Modul-ID + ein Satz). So bleiben
Sicherheits-Updates im Siegel sichtbar, ohne dass ein Forker neu andocken muss.

## Briefkasten pflegen (Netz-Sync §11.6) — Pflicht bei Andock-Bezug

Netzweite Regel (Sages `docs/INTERFACES.md` §11.6), bei uns gelebt über `sbkim/SIGNAL.json`:

- **Sitzungsstart (mit Andock-Bezug):** die `SIGNAL.json` der Peer-Knoten aus deren `raw/main`
  lesen (Sage, Jasons-Tresor). Hat ein Peer `seq > ack[peer]` in **unserem** `sbkim/SIGNAL.json`,
  dessen Briefkasten lesen, handeln, dann `ack[peer]` auf die gelesene `seq` setzen.
- **Sitzungsende nach einem Bau:** in `sbkim/SIGNAL.json` `seq`+1, `lastBuild`+`headline`
  setzen, `history` ergänzen, pushen — **das Pushen IST das Signal** (server-los, kein Daemon).
- **Wer liest automatisch:** `.github/sbkim-watch.mjs` (GitHub Action, zeitgesteuert; Issue nur
  bei Neuem) + der **📬-Knopf** auf der Startseite (live im Browser). Beide nur lesend, kein
  Schreiben ins fremde Repo.

## Daten & Spec

- **Keine personenbezogenen Daten** in Code, Specs, Tests oder `PULS.md`.
- **Spec/Vertrag vor Code**: bei Verträgen zwischen Modulen erst Doku/Schema aktualisieren,
  dann Code — nie umgekehrt.
- **Kein Modul-Mix ohne Zuweisung**: den Scope der zugewiesenen Scheibe respektieren.

## Übergabe (PULS) am Sitzungsende — Pflicht

1. `PULS.md` aktualisieren: Datum, was getan, was bleibt, nächste Schritte.
2. **Manual-Check** vermerken: läuft die Seite im Browser (oder „ungeprüft, weil …").
3. Commit + Push, ein Commit pro Aufgabe.
4. **„Nächste Schritte"-Block direkt in der Chat-Antwort** (2–4 priorisierte Punkte, je
   mit Ein-Satz-Begründung + Reihenfolge-Hinweis, z. B. „braucht PR #X", „wartet auf
   Klaus' Browser-Lauf"). Klaus liest zuerst den Chat, nicht den Dateibrowser.
5. Erstellst du einen Folge-Brief, gib ihn **vollständig als Codeblock im Chat** aus.

## Dokumentations- & Lesepflicht (Brief-Kette) — verbindlich

Damit jede Folge-Sitzung den Stand kennt und nicht blind drauflosbaut, gilt eine
**durchgehende Brief-Kette**. Sie hat zwei Hälften: Pflicht beim **Start** (lesen,
planen) und Pflicht beim **Abschluss** (dokumentieren, nächsten Brief schreiben).

### Pflichtlektüre **vor** jeder Arbeit (in dieser Reihenfolge)

Erst lesen, dann erst denken — **kein** Code, **kein** Bau, bevor das durch ist:

1. `CLAUDE.md` — diese Verfassung.
2. `PULS.md` — aktueller Stand: was getan, was offen, nächste Schritte.
3. **Neuester Brief** in `docs/sessions/BRIEF_*.md` — die geplante Aufgabe + Datenverträge.
4. `status.json` — ehrlicher Real-Anteil / Modul-Status.
5. Die **Doku + den Code der zugewiesenen Scheibe** (relevante `docs/*.md`, `sandbox/…`).

### Erst Überblick, dann bauen (Plan-vor-Code)

- **Nicht sofort bauen.** Zuerst Gesamtüberblick gewinnen: Pflichtlektüre + relevanten
  **Code lesen** + **Plan** formulieren (was wird gebaut / gepflegt / getestet, in welcher
  Reihenfolge, welche Verträge betroffen).
- Den Plan **kurz an Klaus** zeigen (Chat) und Rückmeldung abwarten, bevor größere Bauten
  starten. Erst wenn der Überblick steht, wird Code geschrieben.
- Offene/ungemergte PRs vorher sichten (siehe „PR-Workflow").

**Freibrief-Klausel (befristet):** Gibt Klaus für eine Aufgabe ausdrücklich einen *Freibrief*
(z. B. volle Gestaltungs-Freiheit), entfällt die „Plan-an-Klaus-zeigen"-Pflicht **im
freigegebenen Umfang** — dann **ohne Rückfrage umsetzen**. Ein Freibrief gilt **nur für die
benannte Aufgabe/Sitzung**, ist **nicht** auf spätere übertragbar und **läuft mit deren
Abschluss aus**; eine neue Sitzung braucht eine **neue ausdrückliche Freigabe**. Ohne Freibrief
gilt die normale Plan-vor-Code-Pflicht. Die Leitplanken (Ehrlichkeit, `npm test`, Kein-PII,
Offline, Plan-vor-Code, Brief-Kette) bleiben **immer** unberührt. Der Merge-Schritt selbst
läuft seit 2026-06-28 unter dem netzweiten Selbst-Merge-Freibrief (siehe § Branch & PR-Workflow).

### Dokumentationspflicht **am** Abschluss — Befehl: nächsten Brief schreiben

Jede Sitzung schließt mit einem **neuen Brief** für die Folge-Sitzung. Das ist Pflicht,
nicht Kür:

1. `PULS.md` fortschreiben (Stand: getan / offen / nächste Schritte).
2. **Neuen Brief anlegen** `docs/sessions/BRIEF_<thema>.md` nach `docs/sessions/VORLAGE_BRIEF.md`:
   **Stand · Was geplant · Was gebaut/gepflegt/getestet werden soll · Datenverträge ·
   Akzeptanzkriterien · Reihenfolge · offene Fragen an Klaus.**
3. Im Brief **die Pflichtlektüre + den Abschluss-Befehl wiederholen** (die Kette reißt nie ab).
4. Den vollständigen Brief **als Codeblock im Chat** ausgeben (Klaus liest zuerst den Chat).
5. Alte Briefe bleiben als Historie liegen; der **neueste** gilt.

## Kommunikations-Disziplin

- **Einzelschritte, nicht Block-Anweisungen**: ein konkreter Schritt pro Antwort mit
  klarem Erfolgsmerkmal, dann Feedback abwarten.
- **Klaus ist kein Programmierer** (lernt gern): ruhiger, präziser Ton, kein Angeben,
  Antworten auf Deutsch. Bevorzugt einfache Seiten.
- **Keine Terminal-/Adressleisten-Kommandos für Klaus.** Bedien-Flüsse laufen über
  benannte Knöpfe in der Seite, nicht über die Konsole.

---

# Regeln aus den Live-PWAs (Mixarium & Rezeptbuch, geprüft 2026-05-29)

Beobachtet an `Mein-Mixarium` und `Mein-Rezeptbuch` (echte, deployte SBKIM-PWAs).
Diese Muster sind im Feld erprobt:

- **Verteilbare Werkzeuge = eine einzige `index.html`.** Alle Assets (Icons, Splash)
  **inline als data-URI**, **keine externen Abhängigkeiten** → offline- und
  kopier-tauglich. Gilt für alles, was ein Forker aus der Werkzeugkiste kopiert
  (z. B. Tool-PWA-Container 18). *Die Hub-Seite dieses Repos darf mehrteilig bleiben
  (`assets/…`) — bekannte, bewusste Abweichung zugunsten der Wartbarkeit.*
- **PWA-Grundausstattung:** `lang="de"`, ein Manifest (`app-manifest.json`),
  `theme-color`, `apple-mobile-web-app-capable` / `mobile-web-app-capable` /
  `apple-mobile-web-app-status-bar-style`, Icons/Splash in mehreren Größen als data-URI.
- **Kopf-Kommentar** mit Projektname + **Version** + Jahr + Quell-Kennung.
  **ABER** (Kollision mit unserer Kein-PII-Regel): **kein voller Klarname** im Code —
  neutral halten (Projektname/Handle), nicht der bürgerliche Name.
- **Eruda** (In-Page-DevTools) ist Klaus' akzeptiertes Debug-Werkzeug auf dem Tablet,
  wo es kein Terminal gibt. Optional, da CDN-Abhängigkeit; passt zur Regel „Bedienung
  über Knöpfe/Seite, nicht Konsole". Nicht in Test-/Prüfseiten einbauen.
- **Offline/Service-Worker** ist Standard → die Hard-Reload-Regel (Ctrl+Shift+R nach
  jedem Pull) gilt beim Browser-Lauf.

---

## 🏷️ Gerätename · netzweite Regeln

Der Gerätename gehört **ins Verbinden-Panel**, hineingehängt vom app-eigenen Glue
— **nie** in eine byte-kopierte Panel-Datei. Jedes Feld trägt
`data-sbkim-geraetename`; der Name geht **nur** an Anzeige und Anmeldung, **nie** an
`generateOwnSpore`. Er ist ein Hinweis, kein Vertrauens-Beweis: immer mit der Kennung
zusammen anzeigen.

Diese und die übrigen netzweiten Regeln — Selbst-Merge-Freibrief, frisch von
`origin/main`, Ton, kein PII, Ehrlichkeit — stehen seit 2026-08-22 **einmal** in
**[`Sage-Protokol/docs/NETZWEIT.md`](https://github.com/lausiklauskn-png/Sage-Protokol/blob/main/docs/NETZWEIT.md)** statt wortgleich in bis zu
20 Repos. Verträge: **[`INTERFACES.md`](https://github.com/lausiklauskn-png/Sage-Protokol/blob/main/docs/INTERFACES.md)** · die Fallen beim
Abzweigen und Veröffentlichen: **[`LEHREN.md`](https://github.com/lausiklauskn-png/Sage-Protokol/blob/main/docs/LEHREN.md)** · alte Fassung dieser
Datei: [`docs/archiv/CLAUDE-2026-08-22.md`](docs/archiv/CLAUDE-2026-08-22.md).

## ⬇ Als App installierbar (Klaus 2026-09-30)

Klaus: *„SB·KIMTool·Point soll installierbar sein."* Vorher gab es kein Manifest,
Chrome legte nur eine Verknüpfung an. Neu: `manifest.webmanifest`
(id `/SB-KIMTool-Point/`, Symbole `assets/img/icon-192/512.png?v=2`), `sw.js`
(**Netz zuerst**, Vorrat nur offline, nur eigene Adressen, nur eigene Vorräte
aufräumen: Präfix `kimtool-point-`), in Start, Modell, Werkzeuge, Markt verlinkt
und registriert. `assets/installieren.js` ist dieselbe Datei wie in Sage und den
Tresoren; der Knopf steht auf der Startseite unter der Überschrift (in der
Kopfleiste war kein Platz, sie brach um). Wer eine Datei aus `SHELL` ändert,
erhöht `CACHE` in `sw.js`. ⚠ Am Tablet nicht gemessen.

## 🛡 Prüfliste vor dem KI-Richter (Sage Bau 04.J, 2026-10-14)

Modul 04 und 22 kommen neu aus dem Kanon (Sage #1082, `kanon-verteilen`), in `web/tools/` und `such-tool/modules/`.
Der KI-Richter prüft Suchfrage und Kandidaten mit der Prüfliste (`pruefer-mail.js`, byte-1:1 aus dem
Auslieferungsprüfer); fehlt sie, läuft er nicht. Sie steht überall direkt nach 04: `index.html`, `werkzeuge.html`,
`markt.html`, `such-tool/index.html` (samt Vorrat), im Siegel-Lader `assets/sbkim-siegel.js` und inline in
`such-werkzeug.html` (`npm run build:such-pwa`). Gepinnt in `test/kopien_drift.test.js` (als `kanon: false`, weil
kein Sage-Modul) und bewacht von `test/pruefliste.test.js`.

Gemessen im Browser auf allen fünf Seiten: `prueflisteGeladen === true`. Von Hand gegengeprüft (Zeile weg in
`such-tool/index.html`, in `markt.html`, im Siegel-Lader, im Bau-Skript): je genau eine rote Zeile mit ihrem Namen.
⚠ Das Tablet ist nicht gemessen; ein Urteil der echten KI auch nicht.

## 🛡 Echtheit im Raum (Sage Bau 23.R, nachgezogen 2026-10-15)

Modul 02, 16, 23 und 23-UI kommen neu aus dem Kanon (`kanon-verteilen`, Sammel-Brief Schritt 2, Paket A1) — die echten
Kopien in `web/tools/`. Der Loader `assets/sbkim-siegel.js` bleibt, wie er ist. Die Echtheit einer Karte im Raum wird jetzt
wirklich geprüft (`.valid`), vor dem Zusammenfassen gleicher Namen; Antworten tragen Spore und Unterschrift und gelten nur
vom gefragten Knoten. Pins (16 Zeichen) in `test/kopien_drift.test.js`, Cache `kimtool-point-v11`.
`jasons-bibliothek/index.html` trägt Modul 02 eingebettet und ist neu eingebettet (`test/jason_lib.test.js` verlangt es
byte-genau). ⚠ **Benannt, nicht geändert:** `web/tools/mycelknoten.html` trägt 02 und 16 eingebettet, aber **kein Modul 23** —
dort Modul 16 nachzuziehen hieße, das Siegel eine 23.R-Prüfung behaupten zu lassen, die die Seite nicht leistet. Gemessen:
`npm test` **140 bestanden · 0 fehlgeschlagen**. Gegenprobe von Hand (alte 23-Fassung zurück): Drift-Guard rot.
⚠ Nicht gemessen: das Tablet, ein Raum mit echten fremden Knoten.

## ⬇ Installieren-Erklärtext ohne „Daten löschen“ (2026-10-18)

`assets/installieren.js` neu byte-1:1 aus Sage-Protokol (PR #1151, SHA-256 `09c533b3…2193`). Der alte Rat „Websiteeinstellungen → Daten löschen“ ist ersetzt: auf `lausiklauskn-png.github.io` teilen sich alle Apps einen Speicher, das hätte die Daten ALLER Apps gelöscht. Cache `kimtool-point-v21`, `installieren.js?v=21`. ⚠ Hier pinnt keine Probe die Datei (benannt, nicht nachgebaut).

**Nachtrag 2026-10-18 · Kontrast:** am Handy stand das Erklärfenster hell auf weiß (`color:inherit` erbt helle Schrift, `--flaeche` fehlt → weiß). `assets/installieren.js` neu byte-1:1 aus Sage (#1152, sha `874d2a29…8dc4`): nach dem Einhängen wird der Kontrast gemessen, unter 4,5 steht die Meldung fest `#1a1a1a` auf `#fff`. `installieren.js?v=22`, Cache `kimtool-point-v22`. ⚠ Am Tablet nicht gemessen.

**Nachtrag 2026-10-18 · Knopf in den Einstellungen:** `assets/installieren.js` neu byte-1:1 aus Sage (#1153, sha `e0644084…73c3`, enthält die Kontrast-Sicherung). Keine Einstellungen in dieser Seite, also bleibt der Knopf oben (`data-vor`). `installieren.js?v=23`, Cache `kimtool-point-v23`. ⚠ Am Tablet nicht gemessen.

## ⬇ Installieren-Knopf im Such-Werkzeug (2026-10-18)

`such-tool/` hat keine Kopfleiste und keine Einstellungen; der Knopf steht deshalb fest oben rechts (`data-fest`, Anker `#install-platz`). Eigene byte-gleiche Kopie `such-tool/assets/installieren.js` aus Sage (SHA-256 `e0644084…c3`), weil das Werkzeug eigenständig bleiben muss; im Vorrat, Cache `sbkim-such-tool-v16`. Als App verschwindet er. Gemessen im Browser: sichtbar, als App weg, Meldung lesbar, keine Installierbarkeits-Fehler, 360 px ohne Überlauf. ⚠ Am Tablet nicht gemessen.

## ⬇ Installieren oben in der Kopfleiste, auf allen vier Seiten (Klaus 2026-10-18)

Klaus: *„setze den Installationsbutton oben in die Navi-Leiste zusätzlich … verschwinden, wenn die App installiert ist …
Macht das bitte überall so.“* ⚠ **Tafel-Evolution, benannt:** oben steht *„der Knopf steht auf der Startseite unter der
Überschrift (in der Kopfleiste war kein Platz, sie brach um)“*. Jetzt steht er in der Statusleiste vor `v0.2`, auf
Start, Modell, Werkzeuge und Markt (vorher nur Start). Platzhalter `#install-anker`, Klasse `.kopf-install`. Platz
geschaffen statt neue Zeile: bis 1500 px nur ⬇, `column-gap` 1rem, Gerätename-Feld 100–140 px, und „v0.2“ tritt zurück,
solange der Knopf steht (als App kommt es zurück). Die alte `#installieren`-Regel (Abstand unten 0,6rem) ist raus — sie
machte die Leiste 8 px höher. Gemessen 300–1600 px: Kopfleiste nirgends höher als auf main (einzige Ausnahme: Start/Werkzeuge
bei 300–340 px +2 px), kein Querlauf; als App weg; Meldung lesbar; `getInstallabilityErrors` leer. Cache v24,
`installieren.js?v=24`. `npm test` 144 bestanden (mit `fake-indexeddb`, sonst 2 nicht lauffähig). Am Tablet nicht gemessen.

## Komplett-Knoten neu gespiegelt (2026-12-22, Sage #1211)

`web/tools/mycelknoten.html` kommt aus Sage `929c34a7` (Modul 04 mit Masken-Sperre). Einzige Abweichung vom Original bleibt
`dbSuffix: "toolpoint"` statt `"blp"`; `sha256` in `werkzeugkiste.json` ist die der lokalen Datei, nicht die von Sage (`eb5ebbe2…48c5`).


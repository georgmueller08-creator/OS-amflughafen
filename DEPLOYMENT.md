# GitHub → STRATO verbinden

Dieses Projekt liegt bereits auf einem STRATO-Webhosting-Paket. Ziel: GitHub wird
die Quelle der Wahrheit, und jede Änderung auf `main` landet automatisch per FTPS
auf dem Server.

STRATO-Webhosting bietet **kein SSH und kein Git auf dem Server**. Die Verbindung
läuft deshalb nicht über `git pull` auf dem Server, sondern über einen
GitHub-Actions-Workflow, der die Dateien hochlädt.

```
lokal / GitHub Web  →  git push  →  GitHub (main)  →  GitHub Actions  →  FTPS  →  STRATO
```

---

## Schritt 1 — Serverstand zuerst nach GitHub bringen

**Das muss vor dem ersten Deploy passieren.** Auf dem Server liegt aktuell der
neuere Stand. Würde der Workflow jetzt laufen, überschriebe er ihn mit der
älteren Version aus dem Repository.

1. FTP-Zugangsdaten im STRATO-Kundenlogin holen:
   *Paket verwalten → Verwaltung → FTP-Zugänge*. Dort stehen Server (Host),
   Benutzername und das Passwort (ggf. neu setzen).
2. Mit [FileZilla](https://filezilla-project.org/) verbinden und **den kompletten
   Inhalt des Web-Verzeichnisses herunterladen** (üblicherweise das Verzeichnis,
   in dem du nach dem Login landest). Diese Kopie ist gleichzeitig dein Backup –
   bitte zusätzlich an einem sicheren Ort aufbewahren.
3. Die heruntergeladenen Dateien ins Repository legen und pushen. Entweder über
   die GitHub-Weboberfläche (*Add file → Upload files*) oder lokal:

   ```bash
   git clone https://github.com/georgmueller08-creator/OS-amflughafen.git
   cd OS-amflughafen
   # Serverdateien hier hineinkopieren
   git add -A
   git commit -m "Aktuellen Serverstand von STRATO übernehmen"
   git push origin main
   ```

4. Prüfen: Der Dateibaum auf GitHub muss jetzt exakt dem auf dem Server
   entsprechen.

---

## Schritt 2 — Zugangsdaten als GitHub Secrets hinterlegen

Unter *Settings → Secrets and variables → Actions → New repository secret*
folgende drei Secrets anlegen:

| Name           | Wert                                                              |
|----------------|-------------------------------------------------------------------|
| `FTP_SERVER`   | FTP-Hostname von STRATO, z. B. `ftp.deine-domain.de` (ohne `ftp://`) |
| `FTP_USERNAME` | FTP-Benutzername aus dem STRATO-Kundenlogin                        |
| `FTP_PASSWORD` | Passwort des FTP-Zugangs                                           |

Secrets sind verschlüsselt und in Logs maskiert. Trotzdem sinnvoll: einen
**eigenen FTP-Zugang nur für das Deployment** anlegen, der ausschließlich auf das
Web-Verzeichnis zeigt.

Optional, falls das Ziel **nicht** das Verzeichnis ist, in dem der FTP-Login
landet: unter *Settings → Secrets and variables → Actions → Variables* die
Variable `FTP_SERVER_DIR` anlegen, z. B. `/htdocs/` oder `/app/`.
Der Wert **muss mit einem `/` enden**. Ohne diese Variable wird `./` verwendet.

---

## Schritt 3 — Trockenlauf

Vor dem ersten echten Upload einmal simulieren:

*Actions → „Deploy zu STRATO" → Run workflow* → „Nur simulieren" auf `true`
lassen → *Run workflow*.

Im Log steht dann, welche Dateien hochgeladen **würden**, ohne dass etwas
geschrieben wird. Damit lässt sich prüfen, ob Zugangsdaten und Zielverzeichnis
stimmen.

Häufige Fehlerbilder:

| Meldung im Log                          | Ursache / Lösung                                                       |
|-----------------------------------------|------------------------------------------------------------------------|
| `530 Login incorrect`                   | Benutzername oder Passwort falsch – Secrets prüfen                      |
| `ENOTFOUND` / `getaddrinfo`             | Hostname falsch, oder `ftp://` mit hochgeladen – nur den Host eintragen |
| Zeitüberschreitung beim Verbinden       | `protocol: ftps` in der Workflow-Datei auf `ftp` ändern                 |
| Dateien landen im falschen Ordner       | `FTP_SERVER_DIR` setzen bzw. korrigieren                                |

---

## Schritt 4 — Automatik scharf schalten

Ist der Trockenlauf sauber, den Branch mit dieser Workflow-Datei nach `main`
mergen. Ab dann löst **jeder Push auf `main`** automatisch ein Deployment aus.

Beim allerersten echten Lauf legt die Action die Datei
`.ftp-deploy-sync-state.json` auf dem Server an. Darüber erkennt sie bei
Folgeläufen, welche Dateien sich geändert haben, und überträgt nur diese.

---

## Hinweis zum Dateinamen

Die App heißt derzeit `protokoll.html`. Sie ist damit unter
`https://deine-domain.de/protokoll.html` erreichbar. Soll sie direkt unter
`https://deine-domain.de/` liegen, die Datei im Repository in `index.html`
umbenennen:

```bash
git mv protokoll.html index.html
git commit -m "App als index.html ausliefern"
```

Die alte `protokoll.html` wird dabei **nicht** automatisch vom Server gelöscht –
sie kann danach per FTP von Hand entfernt werden.

---

## Alltag ab jetzt

```bash
git pull origin main        # aktuellen Stand holen
# ... Änderungen an den Dateien ...
git add -A
git commit -m "Beschreibung der Änderung"
git push origin main        # löst automatisch das Deployment aus
```

Ab diesem Zeitpunkt gilt: **Nichts mehr direkt per FTP auf dem Server ändern.**
Sonst laufen die Stände wieder auseinander und der nächste Deploy überschreibt
die manuelle Änderung.

---

## Datenbank und Live-Daten

**Grundregel: Das Repository versioniert Programmcode und Datenbank-*Struktur*,
niemals die erfassten Daten.**

Bei einer MySQL-Datenbank auf STRATO ist das automatisch gegeben: Die Daten
liegen auf dem Datenbankserver, nicht im Web-Verzeichnis. Der `db/`-Ordner
enthält dann `.sql`-Dateien mit `CREATE TABLE …` – also das Schema. Ein Deploy
ersetzt Programmdateien und lässt die Datenbank unberührt.

Anders bei SQLite (`*.db`, `*.sqlite`) oder Ablagen als JSON/CSV: Dort *sind*
die Daten Dateien. Ohne Schutz würde ein Deploy sie mit dem Repository-Stand
überschreiben und die erfassten Protokolle vernichten. Der Workflow schließt
solche Pfade deshalb ausdrücklich vom Upload aus (Block `exclude`).

**Vor dem ersten Deploy prüfen:** Schreibt die Anwendung Dateien im
Web-Verzeichnis – Uploads, Logs, generierte PDFs, Ablagen? Solche Pfade müssen
in `exclude` stehen. Im Zweifel den Trockenlauf aus Schritt 3 nutzen: Er listet
jede Datei auf, die überschrieben würde.

### Zugangsdaten zur Datenbank

Die Datei mit Host, Benutzer und Passwort der MySQL-Datenbank gehört **nicht**
ins Repository – auch nicht in ein privates. Bewährtes Vorgehen:

1. Im Repository liegt eine Vorlage ohne echte Werte, z. B. `config.sample.php`
2. Auf dem Server liegt die echte `config.local.php`, einmalig per FTP angelegt
3. `config.local.php` steht in `exclude` und wird von keinem Deploy angefasst

### Struktur sichern

Ein Schema-Export gehört ins Repository, ein Datenexport nicht:

```bash
# nur Struktur - versionierbar
mysqldump --no-data -u BENUTZER -p DATENBANK > db/schema.sql
```

Ein vollständiger Dump mit echten Protokolldaten enthält voraussichtlich
personenbezogene Daten. Der gehört in ein Backup, nicht in die
Versionsverwaltung.

### Schemaänderungen bei MySQL

Das Deployment überträgt **nur Dateien**. Es führt kein SQL aus. Braucht eine
Codeänderung eine neue Spalte oder Tabelle, läuft der neue Code sonst gegen ein
altes Schema und die Anwendung bricht.

Ablauf bei einer Schemaänderung:

1. Änderung als Datei im Repository ablegen, z. B.
   `db/migrations/2026-09-07-spalte-unterschrift.sql`
2. Datenbank sichern: STRATO-Kundenlogin → phpMyAdmin → *Exportieren*
3. Das SQL in phpMyAdmin ausführen (*SQL*-Reiter)
4. **Erst danach** den Code pushen

Die Reihenfolge ist wichtig: Erst das Schema erweitern, dann den Code, der es
nutzt. Umgekehrt entsteht ein Zeitfenster, in dem die Anwendung Fehler wirft.

Vor dem allerersten Deploy in jedem Fall einmal die vollständige Datenbank
exportieren und sichern - unabhängig davon, dass das Deployment sie nicht
anfasst.

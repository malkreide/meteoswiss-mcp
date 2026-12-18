# CLAUDE.md

## Vor der Arbeit

Klon-Aktualität prüfen — Standard-Branch ermitteln, nicht `main` annehmen:

```bash
B=$(git ls-remote --symref origin HEAD | sed -n 's|^ref: refs/heads/\([^[:space:]]*\).*|\1|p')
git fetch origin "${B:?Standard-Branch nicht ermittelbar}" &&
  git rev-list --count HEAD..FETCH_HEAD
```

Drei Server im Portfolio heissen ihren Standard-Branch `master`
(`openlex-mcp`, `swiss-courts-mcp`, `swisstopo-mcp`); dort scheitert ein fest
verdrahtetes `origin/main` mit «couldn't find remote ref main». Wer das für ein
Netzproblem hält, arbeitet weiter auf genau dem veralteten Klon, vor dem dieser
Absatz warnt. Den `:?`-Schutz nicht weglassen: Bei leerem `B` fetcht git still
den Remote-HEAD und endet mit 0.

Ein veralteter Klon erzeugt eine rote CI, deren Ursache nicht im Diff steht.
Am 3.8.2026 zweimal passiert — beide Male fehlten genau die Commits, die
das Gate einführten, an dem der Branch scheiterte.

Gates lokal fahren, mit der GEPINNTEN ruff-Version aus der CI. Eine andere
Version meldet Abweichungen, die niemand verursacht hat.

## Tests

Gegenprobe ist Pflicht. Ein Test, der grün bleibt, wenn man die
Implementierung entfernt, prüft nichts. Jede neue Zusicherung einzeln
neutralisieren und zeigen, dass genau die zugehörigen Tests fallen.

Zwei Fallen, die beide grün blieben:

- Eine Fake-Uhr, die nur beim Schlafen vorrückt, kann eine Zusicherung über
  echte Zeit nicht widerlegen.
- `monkeypatch.setattr(modul.asyncio, "sleep", ...)` greift ins Modul
  `asyncio` selbst und entschärft die Mechanik im ganzen Prozess. Patche
  einen Modul-Alias (`_sleep = asyncio.sleep`), nicht das fremde Modul.

Handgeschriebene Fixtures kodieren die Annahme des Autors und können sie
nicht widerlegen. Mindestens eine aufgezeichnete Antwort pro externem
Endpunkt, mit Aufnahmedatum.

## Wenn etwas rot ist

Roter Live-Test: erst die Quelle abfragen, dann einordnen. Nicht aus der
Fehlermeldung schliessen. Am 3.8.2026 hiess «nicht gefunden» nicht, dass der
Datensatz weg war, sondern dass die Quelle die Schreibweise ihrer Kopfzeile
gewechselt hatte — vier von sechs Datensätzen produktiv kaputt, alle
Unit-Tests grün.

**Ein 4xx ist kein Nein.** Am 29.8.2026 antwortete `past-publications` in
`swiss-procurement-mcp` auf jede Publikation mit Losen mit HTTP 400. Daraus war
geschlossen worden, die Quelle verweigere diese Auskunft; der Befund stand
datiert im Fixture-Nachweis, ein Test bestätigte ihn, alles blieb grün. Die
Spec desselben Endpunkts führt einen als *optional* deklarierten Parameter
`lotId` — für Publikationen mit Losen ist er Pflicht. Mit ihm antwortet
dieselbe Publikation mit 200. Ein Projekt trug sieben Vorgängerpublikationen,
die der Server als «Quelle nicht erreichbar» wegwarf.

Drei Handgriffe daraus:

- **Die Parameterliste der Spec durchgehen, bevor ein Statuscode eingeordnet
  wird.** «Optional» heisst dort oft «optional für die Mehrheit».
- **Einer deterministischen Absage keinen Wiederholungsrat geben.** «Nicht
  erreichbar, bitte später erneut» ist bei einem 400 falsch und liest sich für
  das Modell wie eine Störung. Den Status mitführen und den fehlenden
  Parameter benennen — den Status, nicht den Antwortkörper.
- **Beide Antworten aufzeichnen, mit und ohne den Parameter.** Eine
  Aufzeichnung nur des Fehlschlags kann nicht zeigen, dass er vermeidbar war;
  dass nur der 400er aufgezeichnet war, ist der Grund, warum der falsche
  Befund nicht auffiel.

**Und ein 403 ist gar keine Auskunft.** Am 29.8.2026 sollten für 42 Repos die
Dependabot-Labels nachgemessen werden. Alle 13 Abfragen des ersten Stapels
kamen zurück als:

```
Failed to find label: API rate limit already exceeded for user ID 8864492.
```

Der gefährliche Teil steht vorn: Das Werkzeug verpackt eine Sperre als
Fund-Fehlschlag. Wer die Zeile überfliegt oder nur auf ein leeres Ergebnis
prüft, zählt 39 Repos als «Label fehlt» und hat seine eigene Erschöpfung
gemessen. Das Limit hängt am Konto, nicht am Repo — derselbe Vormittag hatte
es mit 42 eröffneten und 42 gemergten PRs verbraucht.

Das ist der Absatz darüber, andersherum gelesen: dort war ein 400 eine echte,
wiederholbare Antwort und galt als Störung; hier ist eine Störung als Antwort
verpackt. Entscheidend ist nie der Statuscode, sondern ob die Quelle überhaupt
geantwortet hat.

- **Positivkontrolle im selben Repo.** Ein «nicht gefunden» wird erst dadurch
  zur Messung, dass eine gleichzeitige Abfrage etwas findet.
- **Die Messung entlang der Sperre teilen.** `raw.githubusercontent.com` ist
  ein CDN und nicht die REST-API. Um 11:19:27 UTC lieferte es für
  `register-mcp` HTTP 200, während die Label-Abfrage desselben Repos in
  derselben Minute die Sperre meldete. Alle 42 `dependabot.yml` kamen so
  durch, während die Label-Hälfte stand.
- **Am Token vorbei geht es nicht.** Beide Umwege enden am Agent-Proxy, und
  jeder mit einer eigenen irreführenden Begründung. `api.github.com` ohne
  Zugangsdaten:

  ```
  GitHub access is not enabled for this session. An org admin must connect
  the Claude GitHub App for this organization.
  ```

  Das ist keine Aussage über die Organisation, sondern das, was ohne Token
  kommt. Wer ihr folgt, sucht einen Admin für ein Problem, das keiner hat.
  Die HTML-Seite `github.com/<owner>/<repo>/labels` fällt ebenfalls, aber
  anders:

  ```
  This GitHub API path is not available: sessions are bound to their
  configured repositories. Use repository-scoped endpoints
  (repos/{owner}/{repo}/...).
  ```

  Der Proxy behandelt also auch `github.com` als API-Pfad; die zweite Meldung
  klingt nach einem Scope-Problem und ist doch nur dieselbe Sackgasse. Den
  Token aus der Umgebung in einen curl-Header zu setzen, blockiert der
  Klassifikator. Ob es überhaupt hülfe, ist offen: die Sperre nennt ein
  Nutzerkonto, und ob der Token zu diesem gehört, wurde nie geprüft.
- **Die Sperre gilt nicht dem Dienst, sondern dem Zugangspfad.** Unmittelbar
  nachdem eine Abfrage der Checks eines PR sauber durchlief, meldete die
  Label-Abfrage weiter die Sperre. Von einem blockierten Werkzeug also nicht
  auf «GitHub ist zu» schliessen — und umgekehrt eine gelungene Abfrage nicht
  als Entwarnung für die gesperrte nehmen.

Wann die Sperre fällt, geben diese Beobachtungen nicht her. Die Meldung nennt
keinen Zeitpunkt, und die `X-RateLimit`-Kopfzeilen sind hinter dem Proxy nicht
zu sehen. Belegt sind drei gesperrte Zeitpunkte — 11:14, 11:16 und 11:19 UTC.
Wer daraus eine Dauer macht, hat sie erfunden.

**Und im eigenen Haus dieselbe Asymmetrie: Ein abgefangener Timeout sieht aus
wie ein Befund.** Am 3.9.2026 war die Live-Suite dieses Repos rot
(`actions/runs/33740596284`). Weder Geocoding noch Prognose antworteten, in
beiden Durchgängen. Der Server tut dabei genau das Richtige — er fängt die
`ConnectTimeout` ab und gibt seinen Degradationstext zurück:

```
⚠️ Prognosedaten nicht abrufbar: ReadTimeout
```

Damit ist die Ausnahme weg, und der Test fällt über eine Zusicherung auf den
Inhalt. Im JUnit-XML steht danach ein gewöhnlicher `failure`, und die
Einordnung buchte ihn als `finding`. Die Zusammenfassung darunter behauptete
dann «Zweimal rot, also kein Netzaussetzer» und schickte den Leser zu
`scripts/record_fixtures.py`. Nachgefragt lieferten am selben Tag beide
Endpunkte HTTP 200 in unter einer Sekunde; aufzuzeichnen war nichts. Wer der
Zusammenfassung gefolgt wäre, hätte einen Aussetzer als Fixture verewigt.

Zwei Dinge, die das allein nicht fängt:

- **Die Wiederholung räumt den Aussetzer nicht aus.** Der Workflow fährt einen
  zweiten Lauf, um genau das auszuschliessen — beide Durchgänge blieben ohne
  Antwort. Zwei rote Läufe sind kein Beleg gegen ein Netzproblem, sondern zwei
  Beobachtungen: Eine lange Reihe von Fehlschlägen belegt eine lange Reihe von
  Fehlschlägen, nicht ihre Ursache.
- **Die Grenze läuft nicht am Statuscode, sondern an der Ausnahme.**
  `scripts/classify_live_run.py` liest den Fehlertext jetzt, statt ihn nur zu
  zählen: Steht dort eine Transportausnahme aus httpx' `TransportError`-Baum,
  kam keine Antwort an. `HTTPStatusError` steht bewusst nicht dabei — ein 4xx
  ist eine Antwort, siehe `lotId` oben. `JSONDecodeError` auch nicht: Wer
  unlesbares Zeug schickt, hat geschickt, und genau dafür gibt es die Suite.

**`unknown` nur, wenn ALLE gefallenen Tests stumm blieben.** Sonst versteckt
sich ein echter Formatwechsel hinter dem gleichzeitigen Aussetzer — und das
wäre schlimmer als der Fehler, den dieser Absatz behebt. Bei gemischten Läufen
bleibt es `finding`, und der Grund benennt beide Anteile, damit niemand zwei
Brüche sucht, wo einer ist.

**Dieselbe Falle bei einer Konfigurationsoption: die Vorgabe lesen, bevor man
einen Schlüssel für wirkungslos hält.** Am 29.8.2026 fielen die
`labels:`-Zeilen aus den `dependabot.yml` des Portfolios, begründet mit
«Dependabot legt Labels nicht an». Eine Messung danach zeigte, dass
`dependencies` in 36 von 42 Repos sehr wohl existiert, 35 davon mit GitHubs
Standardbeschreibung. Das las sich zuerst wie ein Beleg, dass die Aktion
falsch war.

Die Optionsreferenz kehrt es um:

```
Dependabot creates these default labels automatically, as necessary in
your repository.

If you define more than one package manager, an additional label for the
ecosystem or language is added to each pull request.

The labels specified are used instead of the default labels.
```

Ohne `labels:` vergibt Dependabot also `dependencies` — und, sobald mehr als
ein Paketmanager deklariert ist, zusätzlich ein Ökosystem-Label — und legt sie
selbst an; eine eigene Liste **ersetzt** diesen Satz, und «if any of these
labels is not defined in the repository, it is ignored». Die Zeile war nicht
wirkungslos — sie tauschte einen sich selbst pflegenden Vorgabesatz gegen eine
starre Liste.

**Die Bedingung nicht weglassen.** Bei nur einem Paketmanager steht das
Ökosystem-Label gar nicht zu; wer es dort trotzdem erwartet, schreibt genau
den Fehlbefund auf, gegen den dieser Abschnitt geschrieben ist — der Abschnitt
liefe an sich selbst vorbei. Im Portfolio deklariert jede `dependabot.yml`
zwei (`pip` und `github-actions`), die Bedingung ist hier also überall
erfüllt; anderswo nicht unbedingt. Aufgefallen ist die fehlende Bedingung
nicht beim Schreiben, sondern durch einen Codex-Review auf
`swiss-environment-mcp` PR #113 — vierzehn Sekunden vor dem Merge desselben
PR.

Was das kostet, ist an `openlex-mcp` gemessen: zwei Ökosysteme deklariert,
also stünden `dependencies` **und** ein Ökosystem-Label zu; vorhanden ist nur
das erste, `github-actions` und `github_actions` fehlen beide (Kontrolle `bug`
vorhanden). `register-mcp` ist die Gegenprobe: dort existieren alle vier
deklarierten Namen mit handgeschriebener Beschreibung, die Liste ist gewollt
und vollständig.

**Dreimal falsch eingeordnet, in drei Richtungen.** Erst die Zeile für bloss
wirkungslos gehalten. Dann die gefundenen Labels für einen Widerspruch. Dann,
auf denselben Fund gestützt, einen richtigen PR geschlossen mit dem Argument,
das Label existiere ja — obwohl es existiert, *weil* die Vorgabe es anlegt.
Der dritte Fehler ist der teuerste, weil er wie eine Messung aussah.

Was die Messung **nicht** hergibt: wer die 36 Labels angelegt hat. Die
Referenz sagt, Dependabot tue es; die Objekt-IDs liegen aber so dicht
beieinander, dass sie eher aus einem Stapellauf stammen. Beides passt zum
Befund, keines ist belegt — die Herkunft blieb ungemessen.

Beim Aufräumen gilt deshalb dieselbe Frage wie bei `lotId`: Was ist die
*Vorgabe*, wenn man das Ding weglässt — nicht bloss, ob der aktuelle Wert
etwas bewirkt.

**`results[0]` ist nur so verlässlich wie die Zusicherung danach.** Pinnt die
Abfrage einen bekannten Datensatz, ist der erste Treffer eine Drift-Wache und
in Ordnung. Hängt die Zusicherung dagegen davon ab, *welche* Variante die
Quelle heute zuoberst hat, prüft der Test den Tag: am 25.8.2026 rot, weil die
neueste Zürcher Publikation zufällig Lose hatte, am 26.8. grün, ohne dass sich
etwas geändert hätte. Den Fall gezielt wählen und beide Zweige fahren.

PR ohne jeden Check ist selten ein Repo ohne CI, meistens ein
Merge-Konflikt: GitHub berechnet dafür keinen Merge-Commit und startet nichts.

**Bei einem blockierten PR nennt der Merge-Versuch den Blocker, jede Ableitung
rät.** `mergeable_state: blocked` bei grüner CI heisst: ein required Kontext
fehlt oder steht nicht auf grün. Welcher, sagt die Einstellung — und die sperrt
der Agent-Proxy mit HTTP 403, ein MCP-Werkzeug dafür gibt es nicht. Der Ausweg
ist nicht Indizienarbeit, sondern ein Merge-Versuch über die API:

```
PUT /repos/<owner>/<repo>/pulls/<n>/merge
405 Required status check "Codex hat diesen Head geprueft" is expected.
```

Der Name steht dort wörtlich so, wie er in der Branch Protection eingetragen
ist. Scheitert der Versuch, kostet er nichts.

Am 24./25.9.2026 über drei Repos vermessen, nachdem ein Gate-Workflow entfernt
worden war und seinen required Kontext ohne Berichterstatter zurückliess:

| Repo | eingetragener Kontext | Art |
|---|---|---|
| `register-mcp` | `Codex hat den PR angesehen` | Check-Run |
| `srgssr-mcp` | `review-abgeschlossen` | Check-Run |
| `fedlex-mcp` | `Codex hat diesen Head geprueft` | Check-Run |

**Warum Ableiten hier systematisch fehlgeht.** GitHub nimmt als Check-Run-Name
den **Job**-Namen, nicht den des Workflows. Zwei der drei Kontexte enthalten die
Zeichenfolge «codex-gate» nicht, obwohl sie aus `codex-gate.yml` stammen; wer in
den Einstellungen danach sucht, findet nichts und hält die Regel für abwesend.
Trug der Job kein `name:`, nimmt GitHub die Job-ID — daher `review-abgeschlossen`.

Zwei Fehlschlüsse sind dabei belegt, beide aus **einer** Beobachtung gezogen:

- Aus einem Commit-Status auf den required Kontext geschlossen. In `fedlex-mcp`
  stand der Status `codex-gate` auf dem Head auf `success` und blockierte
  nichts, während der fehlende Check-Run den Merge hielt. Am Kontroll-PR waren
  beide rot — dort ist nicht zu unterscheiden, welcher von beiden eingetragen
  ist. Genommen wurde der auffälligere.
- Aus einer Check-Run-Liste auf den required Kontext geschlossen. Die Liste
  zeigt, was **berichtet** wurde; eingetragen sein kann ein Name, der gerade
  gar nicht erscheint. Genau das ist der Fall, um den es geht.

**Ein Vorbehalt, der zur Methode gehört:** Die Absage nennt immer nur den
**ersten** fehlenden Kontext. Ist ein zweiter eingetragen, zeigt ihn erst der
nächste Versuch. Nach jeder Änderung an der Einstellung also erneut versuchen,
bis der Merge durchgeht oder ein neuer Name fällt.

Die Kosten der Ableitung sind gemessen: ein Arbeitstag, an dem der PR-Text den
falschen Namen trug und in den Einstellungen nach einer Zeichenfolge gesucht
wurde, die dort nicht steht.

## Ein Codex-Ergebnis lesen

Kein Gate und keine Pflicht: Dieses Repo hat keinen `codex-gate`-Workflow, und
die Regel dazu ist am 23.9.2026 bewusst gefallen (`90123a8`). Codex prüft PRs
hier trotzdem, ausgelöst beim Umschalten von Draft auf «ready». Was dabei
herauskam, steht so:

- **An einem Ort: ein Issue-Kommentar** hinter dem Marker
  `<!-- codex-pull-request-review-summary -->`, also über `get_comments`, nicht
  `get_reviews`. Er wird an Ort und Stelle editiert, erst «🔄 Running», dann
  «✅ Completed». Früh gelesen ist er noch kein Ergebnis; früher zitiert kann er
  überholt sein.
- **Seit spätestens 22.11.2026 (#88) mit maschinenlesbarem Block**; am 9.9.
  (#76) fehlte er noch:

  ```
  <!-- codex-review-state:v1 {"code_review":{"commit_sha":"2929864…",
    "has_any_findings":false,"has_unresolved_findings":false,
    "status":"completed"},"security_review":{… alles null}} -->
  ```

  Geprüft und befundlos ist ein PR, wenn `status` auf `completed` steht,
  `commit_sha` der gemergte Head ist und `has_any_findings` auf `false`. Vorher
  liess sich «ohne Befund» nur aus dem Fehlen weiterer Kommentare erschliessen;
  jetzt sagt Codex es selbst.
- **Wie der Block bei einem Befund aussieht, ist ungemessen.** Alle
  beobachteten Läufe (#74, #75, #76, #88) waren befundlos. Befunde kamen im
  August als eigenes Review-Objekt («💡 Codex Review»); `get_reviews` und
  `get_review_comments` deshalb mitabfragen.
- **Die angekündigten Reaktionen sind keine Quelle.** Der Infokasten verspricht
  👀 während des Laufs und 👍 beim befundlosen Abschluss. Getragen hat der
  Kommentar bei keiner Abfrage eine, zuletzt am 22.11.

**Die Zeit:** Von «ready» bis zum Ergebnis vergingen 99, 84, 85 und 59 Sekunden
(#74, #75, #76, #88). Alle vier wurden vorher gemergt, #88 eine Sekunde nach
«ready». Das Ergebnis kommt dann nachträglich auf dem gemergten Commit, und ein
Befund braucht einen Nachfolge-PR statt einer Korrektur davor.

## Wenn zwei Agenten dasselbe tun

Vor dem Anlegen eines Branches mit vorgegebenem Namen prüfen, ob es ihn schon
gibt:

```bash
git ls-remote --heads origin claude/<name> | wc -l
```

Steht dort `1`, arbeitet jemand anderes daran — mit Schreibrecht auf denselben
Ref.

Ein PR mit leerem Diff wird geschlossen, nicht gemergt. Der Test ist
`get_files` auf dem PR: kommt `[]` zurück, ändert er nichts. Ein grüner Check
sagt dazu nichts — die CI prüft den Head, nicht die Differenz zur Basis.

Am 21.8.2026 liefen zwei Sessions dieselbe Aufgabe über 45 Repos, auf den
Branches `claude/codex-review-audit-templates-9sn6mx` und
`claude/codex-review-audit-7ioh56`. Wo die eine zuerst nach `main` kam, wurde
`main` in den Branch der anderen gemergt und der add/add-Konflikt zugunsten
von `main` aufgelöst. Übrig blieben 14 PRs, die durch sämtliche Gates grün
liefen und nichts enthielten; sie wurden gemergt und hinterliessen leere
Merge-Commits. Mit den zwei Folge-PRs, die aus demselben Grund gegenstandslos
waren, waren 16 der 59 PRs jenes Tages reine Reibung.

Dieselbe Klasse wie der handgeschriebene Stub, der denselben Feldnamen annahm
wie der Code: Nichts ist rot, weil nichts geprüft wird, worauf es ankommt.

## Dieses Repo

**ruff:** exakt gepinnt in `pyproject.toml` unter
`[project.optional-dependencies] dev`; die Version dort nachlesen, nicht hier.
Das ist der einzige Pin im Repo — CI und `.pre-commit-config.yaml`
installieren bzw. rufen daraus, keiner von beiden nennt eine eigene Version.
Deshalb sind die Hooks `repo: local` / `language: system` und nicht
`ruff-pre-commit` (das bräuchte ein zweites `rev:`). Dass das ruff im PATH
wirklich der Pin ist, prüft `scripts/check_ruff_pin.py` als erster Hook.

Einrichten: `pip install -e ".[dev]" && pre-commit install`

**Gate-Befehle, wörtlich aus `.github/workflows/ci.yml`** (Matrix: Python
3.11 / 3.12 / 3.13):

```bash
PYTHONPATH=src pytest tests/ -m "not live"
ruff check src/ tests/ scripts/
ruff format --check src/ tests/ scripts/
grep -rnE '^\s*print\s*\(' src/          # muss LEER sein (OBS-004)
python scripts/tool_hashes.py --write    # danach: git diff --exit-code tool-hashes.json (SEC-022)
python scripts/check_version_sync.py
```

**`scripts/` liegt seit diesem Commit im Gate — vorher nicht, und das war
nicht theoretisch.** Der Befund, der es ausgelöst hat: `ingest_climate_normals.py`
war unformatiert und blieb es, weil kein Gate hinsah. Der erste Lauf mit dem
erweiterten Umfang war deshalb rot; das war die Bereinigung, nicht der Fehler.

Der Umfang steht an **drei** Stellen: zweimal in `ci.yml` und als
`files: ^(src|tests|scripts)/` in `.pre-commit-config.yaml`. Wer eine ändert,
ändert alle — ein pre-commit, das enger greift als die CI, meldet grün, was
danach rot wird, und ein lokales Gate, das die CI nicht reproduziert, ist
schlimmer als keines. Geprüft wird das von nichts; es hängt an diesem Absatz.

`ruff check` und `ruff format --check` sind zwei eigenständige Gates; grün
beim einen sagt nichts über das andere. Der Hash-Guard läuft nur auf 3.13,
weil die Pydantic-Serialisierung versionsabhängig ist — auf 3.11 weicht der
Hash ab, ohne dass etwas kaputt wäre.

**Live-Tests:** `.github/workflows/live-tests.yml`, täglich 05:17 UTC plus
`workflow_dispatch`, fährt `PYTHONPATH=src pytest tests/ -m live` auf 3.13
(DRIFT-005). Ein Fehlschlag wird einmal wiederholt — gegen Netzaussetzer,
nicht gegen echte Brüche. `schedule` greift nur auf `main`; auf einem Branch
lässt sich der Workflow nur von Hand auslösen.

### Release

**Ablauf, in dieser Reihenfolge:**

1. **Version an allen Stellen anheben:** `pyproject.toml` und `server.json`
   (`version` und `packages[0].version`). `python scripts/check_version_sync.py`
   prüft genau diese. Versions-Badges tragen die READMEs hier keine — anders als
   in `swiss-environment-mcp`; käme eine dazu, prüfte das Skript sie mit.
   In `src/` steht keine Nummer; die Laufzeit liest sie aus den Paket-Metadaten
   und meldet lokal erst nach `pip install -e ".[dev]"` die neue.
2. **CHANGELOG:** Aus `[Unreleased]` wird `## [X.Y.Z] - JJJJ-MM-TT` (hier mit
   Bindestrich), darüber ein leeres `## [Unreleased]`. `draft-release.yml`
   übernimmt den Abschnitt **wörtlich** als Release-Text — alles zwischen
   `## [X.Y.Z]` und der nächsten `## [`-Zeile. Oben gehört deshalb eine
   Zusammenfassung hin, die allein steht. `tests/test_draft_release.py` fährt
   den Extraktionsschritt gegen dieses CHANGELOG.
3. **Patch oder Minor wird gemessen, nicht erinnert:** `tool-hashes.json` des
   letzten Tags gegen `HEAD` vergleichen — welche Tools neu, entfernt, geändert:
   `git diff v<letzte> HEAD -- tool-hashes.json`. Verglichen werden die
   **committeten** Dateien; lokal nicht neu erzeugen, der Hash stimmt nur auf
   3.13 (siehe Gates oben). Für v0.7.1 am 26.11.2026: seit `v0.7.0`
   unverändert, also Patch. Die Versionsnummer geht nicht in den Hash ein —
   der Bump auf 0.7.1 liess den Guard auf 3.13 grün (#91). Ein reiner
   Release-Bump braucht also kein neues `tool-hashes.json`.
4. **Nach dem Merge:** Actions → «Draft Release» starten (Version leer = aus
   `pyproject.toml`). Das legt nur einen **Entwurf** an, mit Tag `v<version>`.
   Veröffentlichen ist der unumkehrbare Klick eines Menschen; er startet
   `publish.yml`, dessen PyPI-Job auf die Freigabe im Environment `pypi` wartet.

**Den Release nicht von Hand im Release-UI anlegen.** Passiert ist es nicht
hier, sondern in `swiss-environment-mcp`: Am 22.11.2026 hiess der Tag dort
`V0.7.1`, grosses V. Dessen `publish.yml` rechnete `${GITHUB_REF_NAME#v}` —
dieselbe Zeile stand bis `v0.7.0` auch hier — und strich nur ein kleines `v`.
PyPI bekam korrekt `0.7.1` (der Build liest `pyproject.toml`), die MCP Registry
einen Eintrag `V0.7.1`. Weil das kein Semver ist, wurde er nie «latest»; Clients
sahen weiter die Vorversion. Hier waren bisher alle Tags klein geschrieben
(bis einschliesslich `v0.7.1`) —
gut gegangen ist es, weil sich niemand vertippt hat, nicht weil etwas es
verhindert hätte. Seither prüft `scripts/release_version.py`
im Build-Job, bevor gebaut wird: ein `v` oder `V` wird entfernt, der Rest muss
exakt `pyproject.toml` entsprechen und `X.Y.Z` sein.

`draft-release.yml` ruft dasselbe Skript, statt die Version per `grep` aus
`pyproject.toml` zu lesen wie die Vorlage in `swiss-environment-mcp`: Hier steht
`version     = "…"`, und `grep '^version = '` fände nichts.

**Der erste Release über diesen Weg, gemessen: v0.7.1 am 26.11.2026.** Der
Release entstand **nicht** über `draft-release.yml`, sondern im Release-UI —
genau der Weg, vor dem der Absatz oben warnt. Der Tag war richtig (`v0.7.1`),
deshalb ging alles durch:

| Zeit (UTC) | Schritt |
|---|---|
| 03:52:43 | #91 gemergt (`8cf8a0e`) |
| 03:57:19 | Release `v0.7.1` veröffentlicht |
| 03:57:23–03:57:32 | Build, darin die Tag-Prüfung |
| 03:57:40–03:58:01 | PyPI |
| 03:58:04–03:58:10 | MCP Registry; `registry-status` übersprungen |

Danach PyPI 0.7.1 mit Wheel und sdist, Registry 0.7.1 `active` und «latest».
Mit v0.7.2 in `swiss-environment-mcp` lief es am selben Tag gleich: auch dort
im Release-UI angelegt, letzter Lauf von `draft-release.yml` vom 20.09.2026.

Was daraus folgt:

- **Belegt ist live nur der gute Pfad.** Dass die Tag-Prüfung einen falschen
  Tag abfängt, zeigen die Tests, kein echter Lauf. Sie ist der Grund, warum der
  Weg übers UI heute keinen kaputten Registry-Eintrag mehr erzeugen kann — aber
  ein Release mit Tippfehler endet jetzt in einem roten Build statt in einem
  Entwurf, den man vor dem Klick korrigiert.
- **Der UI-Weg verliert den Release-Text, den der Workflow baut.** Der Text von
  v0.7.1 begann mit der Überschrift `## [0.7.1] - 2026-11-26`, die neben dem
  Titel doppelt stand, und ihm fehlte die Fusszeile mit dem Verweis aufs
  CHANGELOG (am 15.12.2026 nachgezogen, siehe unten). Das Ziel heisst `main`
  statt eines Commits: Der Tag entsteht auf
  dem, was im Moment des Klicks auf `main` liegt, nicht auf dem geprüften
  Merge-Commit. Am 26.11. war das noch derselbe; garantiert ist es nicht.
- **Ob ein Release aus dem Workflow stammt, ist abzulesen, nicht zu erinnern.**
  Ein Lauf in der Liste von `draft-release.yml`, Autor `github-actions[bot]`,
  ein SHA als Ziel und ein Text ohne Überschrift — so sieht `swiss-environment-mcp`
  `v0.7.0` aus (20.09.2026), die Positivkontrolle. v0.7.1 hier zeigt das
  Gegenteil: Autor `malkreide`, Ziel `main`. Die Überschrift vorn war bis zum
  15.12.2026 ein drittes Merkmal; seit der Korrektur des Texts trägt nur noch
  die Lauf-Liste, der Autor und das Ziel. `created_at` eines Release taugt
  dafür nicht: GitHub gibt dort das Datum des Commits an, nicht das der
  Anlage.

```bash
curl -sS "https://api.github.com/repos/<owner>/<repo>/actions/workflows/draft-release.yml/runs?per_page=3" \
  | jq -r '.total_count, (.workflow_runs[] | .created_at)'
curl -sS "https://api.github.com/repos/<owner>/<repo>/releases/tags/v<version>" \
  | jq -r '.author.login, .target_commitish, (.body | split("\n")[0])'
```

Bei der Kontrolle nach v0.7.1 wurden nur die Ziele abgefragt — PyPI, Registry,
Tag —, nicht der Weg; dass der Workflow gar nicht lief, fiel erst beim
Schreiben dieses Abschnitts auf. Die zwei Abfragen oben gehören deshalb mit zur
Nachkontrolle.

**Ein Release-Text lässt sich nachträglich korrigieren, aber nicht vom
Agenten.** Am 15.12.2026 bekamen v0.7.1 hier und v0.7.2 in
`swiss-environment-mcp` den Text, den `draft-release.yml` gebaut hätte. Der
Ablauf:

1. **Den Text bauen wie der Workflow.** Den Abschnitt mit demselben `awk` aus
   dem CHANGELOG auf `main` ziehen, dann eine Leerzeile, `---`, eine Leerzeile
   und die Zeile «Vollständiges Änderungsprotokoll: [CHANGELOG.md](CHANGELOG.md)»
   anhängen, genau wie der Schritt in `draft-release.yml`.
2. **Gegen den Live-Text vergleichen, bevor man ihn ersetzt.** Bei v0.7.1 hier
   ging es um mehr als die Form: Der Live-Text behauptete, v0.7.1 sei der
   erste Release «über das neue `draft-release.yml`». Die Korrektur stand seit
   #92 im CHANGELOG, aber nicht im Release. Bei `swiss-environment-mcp` v0.7.2
   war der Abschnitt dagegen Zeile für Zeile gleich dem Live-Text ohne dessen
   Überschrift; dort änderte sich nur die Form. Nur der Vergleich zeigt,
   welcher der beiden Fälle vorliegt.
3. **Ersetzen muss ein Mensch.** Ein `PATCH` auf den Release v0.7.1 aus der
   Session kam am 14.12.2026 mit HTTP 403 zurück:

   ```
   Creating, editing, or deleting releases is not permitted for this session type.
   ```

   Der Verweis in der Antwort zeigt auf `docs.anthropic.com`; die Absage kommt
   also vom Proxy, nicht von GitHub (die Kopfzeile `x-github-request-id` wurde
   dabei nicht geprüft). Nicht umgehen. Gewirkt hat beim Menschen
   `gh release edit v<version> -R <owner>/<repo> --notes-file <datei>`, mit
   einer Datei, die auf **seinem** Rechner liegt; ein Pfad im Scratchpad der
   Session existiert dort nicht. Zweimal scheiterte der Befehl genau daran
   («The system cannot find the file specified»).
4. **Die API ist die Quittung, nicht die Rückmeldung.** Hier hiess es zweimal
   «Text eingefügt» (im Web-Editor), und die API meldete beide Male den alten
   Text mit unverändertem `updated_at`. Warum, ist nicht geklärt. Erst
   `gh release edit` kam an. Geprüft wird mit `-H "Cache-Control: no-cache"`,
   an `updated_at` (nicht `created_at`), am neuen Satz und an der Fusszeile.

Gemessen danach: v0.7.1 `updated_at` 2026-12-15, 04:29:14 UTC, der Text gleich
der gebauten Datei bis auf eine Leerzeile am Ende, die `gh` anhängt; der Satz
«Korrigiert am 26.11.2026» und die Fusszeile sind drin, die Überschrift ist
weg. Der Tag blieb auf `8cf8a0e`. **Das Bearbeiten löst keinen Release aus:**
`publish.yml` hört nur auf `release: types: [published]`, und der letzte Lauf
blieb der vom 26.11.2026. Autor und Ziel ändern sich durch das Bearbeiten
nicht; die Herkunft aus dem UI bleibt damit ablesbar.

**Die älteren Releases, am 15.12.2026 durchgesehen.** Alle 10 Releases hier und
die 12 von `swiss-environment-mcp` wurden gegen den `awk`-Auszug aus dem
CHANGELOG auf `main`, gegen die Tags, gegen `pyproject.toml` am Tag und gegen
die Uploads auf PyPI geprüft. Für dieses Repo:

| Befund | Releases |
|---|---|
| stimmt | v0.7.1 |
| nur Form: Überschrift vorn, keine Fusszeile, sonst Zeile für Zeile der CHANGELOG-Abschnitt | v0.7.0, v0.6.1, v0.6.0, v0.5.0, v0.4.0 |
| offener Codeblock am Ende | v0.3.0 |
| Inhalt falsch | v0.2.1: Ein Paket 0.2.1 gibt es nicht, der Release hat 0.2.0 veröffentlicht; der CHANGELOG-Link zeigte auf den Tag `v0.2.0`, dessen CHANGELOG noch keinen Abschnitt 0.2.0 hat; dazu ein offener Codeblock |
| leer | v0.2.0, v0.1.0 |

Die neun Korrekturen hier liefen am 17.12.2026 zwischen 05:18:14 und 05:18:21
UTC, zusammen mit acht in `swiss-environment-mcp`: ein Skript des Menschen, das
je Datei `gh release edit` aufruft. Gemessen danach wie oben: alle 17 Texte
gleich den Dateien, Tags, Status, Autor und Ziel unverändert, kein neuer Lauf
von `publish.yml`. Die Formfälle tragen jetzt den Workflow-Text. Handgeschriebene
Texte aus der Zeit vor dem Workflow wurden nur so weit geändert, wie ein Fehler
belegt war, und nicht durch den CHANGELOG-Abschnitt ersetzt: v0.2.1 bekam einen
datierten Hinweis vorn, den richtigen Link und den schliessenden Codezaun,
v0.3.0 nur den Zaun. Was dort nach der letzten Zeile hätte stehen sollen, ist
nicht bekannt; ergänzt wurde nichts. v0.1.0 trägt jetzt den CHANGELOG-Abschnitt
0.1.0, v0.2.0 eine Erklärung, was der Tag enthält; beide mit Vermerk, dass der
Text bis dahin leer war. Die Vermerke in den Texten nennen den 15.12.2026, den
Tag, an dem sie geschrieben wurden; auf GitHub stehen sie seit dem 17.12.

Was dabei aufgefallen ist:

- **Tag-Name und Paketversion sind zwei Dinge.** `v0.2.0` liegt auf einem Commit
  mit `version = "0.1.0"`; der Release löste am 01.04.2026 «Publish to PyPI» aus,
  und zwei Minuten danach kam 0.1.0 auf PyPI. Ebenso brachte `v0.2.1` das Paket
  0.2.0. `v0.1.0` hatte noch gar keinen Workflow, auch keinen Publish-Workflow.
  Dieselbe Klasse wie `V0.7.1` in `swiss-environment-mcp`; heute verhindert
  `scripts/release_version.py` das. Belegt ist es nur über `pyproject.toml` am
  Tag, die Lauf-Liste und die Upload-Zeit auf PyPI, nicht über den Tag-Namen.
- **Texte aus dem Release-UI tragen CRLF-Zeilenenden**, der `awk`-Auszug nicht.
  Vor dem Vergleich `tr -d '\r'`, sonst weicht jede Zeile ab.
- **Eine Abweichung um genau die Fusszeile ist ein Fehler des Vergleichs.** Der
  erste Durchlauf meldete bei v0.7.1 vier abweichende Zeilen: Das Abschneiden
  der Fusszeile scheiterte an einer Leerzeile dahinter. Der Release war richtig.
- **Ein Lauf in der Liste von `draft-release.yml` ist kein Beleg für einen
  Release aus dem Workflow.** Hier hat der Workflow nie gelaufen. In
  `swiss-environment-mcp` lief er am 28.07.2026 dreimal mit Erfolg, und der
  Release desselben Tages stammt trotzdem aus dem UI. Die Lauf-Liste zählt nur
  zusammen mit Autor und Ziel.
- **Zu zwei Tags gab es keinen Release:** `v0.3.2` und `v0.3.3`. Auf PyPI liegt
  trotzdem 0.3.3. Für `v0.3.3` ist der Release am 18.12.2026 nachgereicht
  (siehe unten). `v0.3.2` hat weiterhin keinen, denn zu ihm gibt es kein
  Paket. Die Tag-Liste und die Release-Liste sind zwei Abfragen:

  ```bash
  curl -sS "https://api.github.com/repos/<owner>/<repo>/tags?per_page=100" | jq -r '.[].name'
  curl -sS "https://api.github.com/repos/<owner>/<repo>/releases?per_page=100" | jq -r '.[].tag_name'
  ```

- **Die Meldung «durch» ist keine Quittung, wie oben unter 4.** Eine Kontrolle
  am 16.12.2026 um 08:24 UTC fand alle 17 Texte unverändert, mit frischer
  Antwort. Die `updated_at` der korrigierten Releases stammen alle vom 17.12.,
  05:18 UTC.

**Einen Release nachreichen heisst veröffentlichen, und das startet
`publish.yml`.** Am 18.12.2026 bekamen `v0.3.3` hier und `v0.2.3` in
`swiss-environment-mcp` ihren Release. Angelegt hat ihn der Mensch: Die Session
bekommt für das Anlegen dieselbe 403-Absage wie für das Bearbeiten (oben
unter 3). Die zwei Schalter dabei:

```bash
gh release create v<version> -R <owner>/<repo> --verify-tag --latest=false \
  --title v<version> --notes-file <datei>
```

- **`--verify-tag`** bricht ab, wenn der Tag fehlt. Ohne den Schalter legt
  `gh` einen neuen Tag auf dem Default-Branch an.
- **`--latest=false`**, sonst wird der alte Release zu «Latest». Danach
  gemessen: `releases/latest` blieb hier v0.7.1 und in `swiss-environment-mcp`
  v0.7.2.

Der Release löst `publish.yml` aus, und zwar **in der Fassung am Tag**. An
beiden Tags hat der Workflow keine Tag-Prüfung und keinen Registry-Job, nur
Build und PyPI. Der Upload kann nur scheitern, denn die Dateien liegen schon
auf PyPI, und `skip-existing` ist nicht gesetzt.

**Den Workflow kurz zu deaktivieren hat den Lauf nicht verhindert.** Das
Skript rief je Repo `gh workflow disable publish.yml` auf, legte den Release an
und rief gleich danach `gh workflow enable publish.yml` auf. Alle drei Schritte
meldeten Erfolg. Trotzdem:

| Repo | Release veröffentlicht (UTC) | Lauf angelegt (UTC) |
|---|---|---|
| `swiss-environment-mcp` | 07:53:36 | 07:53:38 |
| `meteoswiss-mcp` | 07:53:38 | 07:53:40 |

Wann genau das Deaktivieren und das Einschalten wirkten, ist nicht gemessen.
Naheliegend ist, dass GitHub den Event erst nach dem Wiedereinschalten
auswertete; belegt ist das nicht. Ob ein länger deaktivierter Workflow den Lauf
verhindert, ist nicht ausprobiert.

**Geschützt hat die Freigabe im Environment `pypi`.** Beide Läufe bauten grün
und blieben am PyPI-Job stehen (`waiting`). Danach:

- Hier brach der Agent den Lauf ab, mit
  `POST repos/<owner>/<repo>/actions/runs/<id>/cancel`. Die Antwort war
  `202 Accepted`, mit `x-github-request-id`; Lauf und Job stehen auf
  `cancelled`.
- In `swiss-environment-mcp` wurde der Job um 08:34 UTC mit dem Konto
  `malkreide` freigegeben und scheiterte mit `400 File already exists`. Er
  bleibt rot in der Lauf-Liste; auf PyPI blieben die zwei Dateien vom
  07.06.2026. Abbrechen ging dort nicht mehr: Dieselbe Abfrage antwortete mit
  `409 Cannot cancel a workflow run that is completed`.

Nach einem Nachtrag also die Lauf-Liste von `publish.yml` ansehen und einen
wartenden Lauf **abbrechen, nicht freigeben**. Ein freigegebener Lauf ändert
nichts, hinterlässt aber einen roten Lauf, den nur Löschen entfernt.

**Ein grüner Publish-Lauf ist kein Beleg.** In `swiss-environment-mcp` waren am
22.11.2026 alle drei Jobs grün, und die Registry führte trotzdem die
Vorversion. Nach jedem Release beide Ziele selbst abfragen:

```bash
curl -sS https://pypi.org/pypi/meteoswiss-mcp/json | jq -r .info.version
curl -sS "https://registry.modelcontextprotocol.io/v0/servers?search=io.github.malkreide/meteoswiss-mcp&version=latest" \
  | jq -r '.servers[].server.version'
```

**Reparieren ohne neuen Release** — Handstart von `publish.yml`, nur auf
`main`; Build und PyPI werden dabei immer übersprungen:

- `action: publish` (Standard): nur der Registry-Job, Version aus
  `pyproject.toml`, die auf PyPI liegen muss. Ein zweiter Release würde nicht
  helfen: PyPI lehnt eine vorhandene Version ab (kein `skip-existing`), und der
  Registry-Job hängt am PyPI-Job.
- `action: set-status` mit `version`, `status`, `message`: setzt den Status
  **genau einer** Version (`deleted`/`deprecated`/`active`). Löschen geht in
  der Registry nicht («Server metadata is never permanently removed»);
  `deleted` blendet aus den Standardlisten aus, bleibt mit
  `include_deleted=true` abrufbar und ist mit `active` umkehrbar. Die aktuelle
  Version aus `pyproject.toml` lässt sich nicht verstecken.

Hier ist keiner der beiden Handstarts bisher gelaufen (Stand 26.11.2026). In
`swiss-environment-mcp` liefen beide, mit identischem Workflow: am 22.11.2026 das Nachreichen von
`0.7.1`, am 24.11.2026 `V0.7.1` → `deleted`.

**Beim Handstart ist die Lauf-Liste die Quittung.** In `swiss-environment-mcp`
hiess es am 22. und am 24.11.2026 zweimal «gestartet», und es war **kein** Lauf
entstanden — weder grün noch rot, gar keiner. Ein Lauf, der an einer Sperre
scheitert, steht rot in der Liste; fehlt er, ist der Start nicht bei GitHub
angekommen:

```bash
curl -sS "https://api.github.com/repos/<owner>/<repo>/actions/workflows/publish.yml/runs?event=workflow_dispatch&per_page=3"
```

Der Agent kann den Handstart selbst auslösen (GitHub-MCP `actions_run_trigger`,
Methode `run_workflow`). Weil das PyPI oder die Registry verändert, nur auf
ausdrückliche Bitte. Wie `schedule` steht auch `workflow_dispatch` erst zur
Verfügung, wenn der Workflow mit diesem Auslöser auf `main` liegt — weder der
Handstart von `publish.yml` noch `draft-release.yml` lassen sich vor dem Merge
ausprobieren.

**`mcp-publisher` lokal auszuführen ist kein Weg.** Das Berechtigungssystem der
Agent-Umgebung hat Herunterladen und Starten des Binary am 22.11.2026
abgelehnt, und ohne Login des Maintainers könnte es ohnehin nichts ändern. Die
Registry-Aktionen laufen über `publish.yml` mit GitHub-OIDC. Die Befehle stehen
in der [CLI-Referenz](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/cli/commands.md).

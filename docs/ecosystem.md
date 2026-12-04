# Wie es funktioniert — witty und deine Projektquelle

Diese Dokumentation erklärt, wie witty mit dem Ort zusammenspielt, an dem dein Projekt liegt (GitHub-Repo, Google Doc, Notion-Seite, Ordner …), und wie du beides als PM verbindest. Jeder Abschnitt endet mit einer kurzen 🔧-Randnotiz für technisch Interessierte — für den täglichen Gebrauch reicht der Haupttext.

Auch live in witty selbst: `index.html` ist die Startseite (Claim + CTAs oben, Erklärung darunter); das eigentliche Tool liegt unter `app.html`.

---

## 1. Überblick: Wer macht was

Zwei klar getrennte Rollen:

- **Deine Projektquelle** ist das **System of Record**: Code, Notizen, Konzepte, Tasks — wo auch immer du sie pflegst. witty schreibt dir keinen Ort vor.
- **witty** ist eine **PM-Audit-Linse**: Es stellt die richtigen Fragen entlang eines 14-Schritte-Schemas (Problem → Zielgruppe → Geschäftsmodell → ... → Go-to-Market) und erzeugt daraus einen Prompt, den eine LLM-Session (Claude, ChatGPT, ...) beantwortet.

Der Witz an der Verbindung: **witty selbst greift nie auf deine Quelle zu.** Es gibt keine Schnittstelle, keinen Login, keinen Server dazwischen. witty schreibt nur den Link in den Audit-Prompt — die ausführende LLM-Session liest die Quelle mit ihren eigenen Werkzeugen. Deshalb ist witty anbieterunabhängig: Was die Session lesen kann, funktioniert.

> 🔧 **Technisch:** witty = eine einzelne `app.html` (~3300 Zeilen), kein Backend. Die einzige Kopplung ist ein Text-Link im Prompt, kein API-Call — dadurch gibt es weder CORS- noch Auth-Probleme auf witty-Seite. Zugriffsrechte regelt die LLM-Session (eigener HTTP-Zugriff, GitHub-CLI, Google-Drive-Connector, lokales Dateisystem …).

---

## 2. witty allein

witty stellt dir für ein Projekt 14 Schritte eines PM-Schemas — von der ersten Problemhypothese bis zum Go-to-Market — als Fragenkatalog bereit. Du füllst ein kurzes Formular aus (Projektname, Beschreibung, aktuelle Phase, optional den Link zu deiner Projektquelle), witty generiert daraus einen langen, präzisen Audit-Prompt. Den kopierst du in eine LLM-Session deiner Wahl; die Antwort — ein vollständiges Markdown-Dokument — lädst du zurück in witty, das es lesbar aufbereitet (Ampel-Status pro Schritt, Geschäftsmodell-Canvas, Mini-P&L, Roadmap).

Bewusste Grenzen: witty hat **kein Backend, keinen eigenen LLM-Aufruf, keine Datenbank**. Das erzeugte Markdown-Dokument *ist* der gesamte Zustand — lädst du es später wieder, ist alles wieder da. Kein Login nötig, keine Cloud-Abhängigkeit außer der einen LLM-Session, die du sowieso schon nutzt.

> 🔧 **Technisch:** Prompt-Generierung in `PROMPTS.de`/`PROMPTS.en` (String-Templates), Formular-Logik in `buildPrompt()`. Die interaktiven Widgets (Business Model Canvas, P&L, Roadmap) heißen intern "Breakouts" — jedes liest einen ` ```witty:<name>``` `-Block aus dem geladenen Markdown, macht ihn bearbeitbar und schreibt ihn beim Speichern zurück in dieselbe Markdown-Datei. Registry in `BREAKOUTS`.

---

## 3. Die Projektquelle — Schritt für Schritt als PM

1. **Link besorgen**: Kopiere den Link zu dem Ort, an dem dein Projekt liegt — ein GitHub-Repo (oder ein Ordner darin), ein Google Doc, eine Notion-Seite, bei einer lokalen Session auch ein Ordnerpfad.
2. **In witty eintragen**: Im Formular unter „Wo liegt dein Projekt?“.
3. **Prompt generieren und ausführen**: witty ergänzt den Audit-Prompt um die Anweisung, die Quelle *vor* dem Audit zu lesen. Du kopierst den Prompt in deine LLM-Session wie gewohnt.
4. **Ergebnis ablegen (optional)**: Kann die Session in die Quelle schreiben, bietet sie nach dem Audit an, das Ergebnis dort abzulegen (z. B. als `PM-STATUS.md` im Repo oder als neue Notiz). Ungefragt schreibt sie nichts — du entscheidest. Sonst lädst du das Dokument wie gewohnt herunter.

Was der Prompt der LLM-Session dabei mitgibt:

- **Die Quelle schlägt das Formular.** Sind Beschreibung, Ziel, Zahlen oder Konkurrenz im Formular leer oder veraltet, übernimmt sie die Angaben aus der Quelle, statt nachzufragen.
- **Nicht raten.** Kommt sie nicht an die Quelle heran (privates Repo, kein Connector), bittet sie dich, den Inhalt einzufügen.
- **Zugangsschlüssel bleiben geheim.** Enthält der Link einen Token oder ist ein Freigabe-Link, wiederholt sie ihn nicht im Output.

Ergebnis: Dein Audit basiert auf dem echten, aktuellen Projektstand statt auf dem, was du gerade im Kopf hast.

**Abgrenzung zu „Ressourcen“:** Das Formularfeld „Ressourcen“ ist für Belege von außen (Websites, Studien, Konkurrenz-Seiten). Die Projektquelle ist dein eigener Stand.

> 🔧 **Technisch:** Feld `proj-source`, gelesen in `projectBlock()`, eingebaut in `buildPrompt()`, im `witty:project`-Block als `source:` mitgespeichert. Ältere Snapshots mit `cnslproj:` und alte localStorage-Werte (`witty.proj.cnslproject`) werden beim Laden automatisch ins neue Feld übernommen.

---

## 4. Formular-Persistenz: nichts geht verloren

Früher musste man Projektname, Beschreibung & Co. bei jedem neuen Audit erneut eintippen. Jetzt schreibt witty diese Angaben direkt mit ins generierte Dokument — unsichtbar im Markdown, aber maschinenlesbar. Lädst du später eine neuere Version desselben Projekts, füllt sich das Formular automatisch wieder.

> 🔧 **Technisch:** `witty:project`-Fence, erzeugt in `projectBlock()`, beim Laden über `restoreProjectMeta()`/`renderProjectMeta()` zurück in die Formularfelder geschrieben. Die LLM-Session wird im Prompt angewiesen, diesen Block unverändert in ihre Antwort zu übernehmen.

---

## 5. Iterieren statt neu auditieren

Fehlt in einem geladenen Audit etwas — z. B. die Gründungsgeschichte eines Projekts — musst du nicht bei null anfangen. Klick bei dem betroffenen Schritt auf "+ Anmerkung", schreib deine Ergänzung als Freitext. witty sammelt alle offenen Anmerkungen in einem eigenen "Update"-Tab (der nur erscheint, wenn wirklich etwas offen ist) und baut daraus einen zweiten, kürzeren Prompt: "Arbeite diese Anmerkungen ein, alles andere bleibt unverändert." Das Ergebnis ist eine neue Snapshot-Version, keine Neuerfindung des ganzen Dokuments.

> 🔧 **Technisch:** `witty:pending`-Fence (`step: N` + Freitext), UI-Tab `grpUpdate`. Separater Prompt-Baustein erzeugt eine v+1-Version; die LLM-Session wird angewiesen, alle unveränderten Abschnitte zeichengenau zu übernehmen und den `witty:pending`-Block danach nicht mehr auszugeben.

---

## 6. Vergleichen: was hat sich getan

witty hat einen "Vergleich"-Tab, der zwei geladene Snapshots desselben Projekts gegenüberstellt — lokal, rein aus den beiden Dateien. Praktisch, wenn du schnell sehen willst, was sich zwischen zwei Audit-Läufen verändert hat, ohne beide Dokumente Zeile für Zeile selbst zu lesen.

> 🔧 **Technisch:** `compareDocs()`/`renderCompare()`, rein dateibasiert (zwei Markdown-Strings verglichen), unabhängig davon, ob die Snapshots in deiner Projektquelle abgelegt sind.

---

*Stand: 2026-12-04. Diese Datei liegt unter `witty/docs/ecosystem.md`, die dazugehörige Live-Seite ist `witty/index.html`. Beide werden bei größeren Änderungen am Ökosystem aktualisiert.*

# witty

PM-Awareness-Werkzeug: 14 Schritte von Spark bis Snapshot, ein Audit-Prompt für eine LLM-Session, Breakouts (BMC, Mini-P&L, Roadmap). Live auf witty.aisu.studio (GitHub Pages, `CNAME`). Allgemeine Regeln stehen in `~/.claude/CLAUDE.md`.

## Wo was liegt
- `index.html`: Landingpage. `app.html`: das Werkzeug (eine Datei, kein Backend, kein Build).
- `docs/pm-flow-concept.md`: **Quelle der Wahrheit** für die 14 Schritte. Der Audit-Prompt in `app.html` (`PROMPTS.de`/`PROMPTS.en`) ist eine Übersetzung davon: Ändert sich das Schema, wird der Prompt im selben Zug nachgezogen.
- `docs/ecosystem.md`: Zusammenspiel mit der Projektquelle (GitHub, Google Docs …).
- `PM-STATUS.md`: witty auditiert sich selbst; `docs/PM-STATUS-v0.1.md` ist die ältere Fassung.
- `design/tokens.css`, `fonts/`: Gestaltung. `cnsl/`: CNSL-Ansicht.

## Regeln
- **Das Repo ist öffentlich.** Audits und Coachings echter Projekte (`Witty Coaching/`) bleiben lokal und werden nie committet.
- Zweisprachig DE/EN von Anfang an; Klartext zuerst, Fachbegriff als Lern-Anker.
- `main` ist live. Nach `main` nur auf Doms OK.
- Commits: ein englischer Satz, der die Änderung aus Nutzersicht beschreibt (siehe `git log`).

## Vorschau
`python3 -m http.server 8765` im Repo-Root (als `witty` in `.claude/launch.json`).

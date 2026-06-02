# AI PR Summary Bot

## Problem
In aktiven Repositories sammeln sich täglich viele Pull Requests an. Reviewer mussten jeden PR manuell sichten, um Umfang und Auswirkung einzuschätzen. Das kostete Zeit und führte zu uneinheitlich dokumentierten Änderungen.

## Lösung
Ein GitHub-Bot, der bei jedem geöffneten oder aktualisierten Pull Request den Diff einliest, ihn an ein Large Language Model übergibt und eine strukturierte Zusammenfassung als Kommentar postet. Die Zusammenfassung enthält Zweck der Änderung, betroffene Bereiche und mögliche Risiken. Ausgelöst wird der Bot über GitHub-Webhooks; sensible Inhalte werden vor der Übergabe gefiltert.

## Tech-Stack
- Node.js
- GitHub Webhooks & REST API
- LLM-API (Anthropic-kompatibel)
- Serverless Function (Event-getrieben)

## Ergebnis
- Reviewer erhalten sofort eine konsistente Übersicht je PR.
- Spürbar schnellerer Einstieg in den Review-Prozess.
- Einheitliche Dokumentation der Änderungen direkt im PR-Verlauf.

## Link
_[Platzhalter — Demo oder Repo]_

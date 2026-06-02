# Case Study: Automatisierung eines manuellen Freigabeprozesses

> Anonymisierte Darstellung. Keine echten Kunden- oder Firmendaten.

## Ausgangslage

Ein wiederkehrender Freigabeprozess (Eingang → Prüfung → Genehmigung →
Dokumentation) wurde vollständig manuell abgewickelt. Anfragen kamen per
E-Mail, wurden in Listen übertragen und einzeln nachverfolgt. Folgen:

- Durchlaufzeit pro Vorgang: **~2 Werktage**.
- Hoher manueller Aufwand, fehleranfällige Datenübertragung.
- Keine durchgängige Nachvollziehbarkeit.

## Vorgehen

1. **Analyse** – Prozess aufgenommen, Engpässe und Medienbrüche identifiziert.
2. **Zieldesign** – ereignisgesteuerter Ablauf statt manueller Listen.
3. **Umsetzung** – Eingang über ein Formular, Validierung per Skript,
   Genehmigungsschritt über eine Workflow-Engine, Dokumentation automatisch
   in das führende System geschrieben.
4. **Test & Rollout** – schrittweise Einführung, Monitoring der Kennzahlen.

## Lösung

```mermaid
flowchart LR
    A[Formular-Eingang] --> B[Automatische Validierung]
    B --> C{Regelprüfung}
    C -->|ok| D[Genehmigungs-Workflow]
    C -->|Rückfrage| E[Benachrichtigung an Antragsteller]
    D --> F[Automatische Dokumentation]
    F --> G[Statusmeldung]
```

- **Tech-Stack:** Workflow-Automatisierung, REST-APIs, Python-Skripte,
  Benachrichtigungen per E-Mail/Chat.
- **Prinzip:** kleine, klar getrennte Schritte; idempotente Verarbeitung.

## Ergebnis

| Kennzahl | Vorher | Nachher |
|---|---|---|
| Durchlaufzeit | ~2 Werktage | **< 2 Stunden** |
| Manuelle Schritte | 7 | 1 (nur Genehmigung) |
| Übertragungsfehler | regelmäßig | nahezu eliminiert |

**Zeitersparnis:** ca. **80 %** der bisherigen Bearbeitungszeit.

## Learnings

- Frühe Prozessaufnahme spart spätere Nacharbeit.
- Idempotenz und Logging sind Pflicht für verlässliche Automatisierung.
- Ein einziger verbleibender manueller Schritt (Genehmigung) erhöht Akzeptanz
  und Kontrolle, ohne den Effizienzgewinn zu schmälern.

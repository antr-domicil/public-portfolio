# Salesforce ↔ M365 Integration

## Problem
Vertriebs- und Kundendaten lagen in Salesforce, während Termine, Dokumente und Kommunikation in Microsoft 365 verwaltet wurden. Daten wurden doppelt gepflegt, was zu Inkonsistenzen und manuellem Abgleich führte.

## Lösung
Eine bidirektionale Integration, die ausgewählte Datensätze zwischen Salesforce und Microsoft 365 synchronisiert. Änderungen in Salesforce lösen über Platform Events einen Sync aus; relevante Objekte werden via Microsoft Graph API als Kalendereinträge, Aufgaben oder SharePoint-Dokumente gespiegelt. Eine schlanke Middleware übernimmt Mapping, Konfliktauflösung und Retry-Logik. Authentifizierung erfolgt über OAuth 2.0.

## Tech-Stack
- Salesforce (Apex, Platform Events, Flows)
- Microsoft Graph API
- Power Automate
- Middleware (REST, OAuth 2.0)

## Ergebnis
- Eliminierung der doppelten Datenpflege.
- Konsistente Daten über beide Plattformen hinweg.
- Weniger manueller Abgleich, schnellere Bereitstellung von Informationen.

## Link
_[Platzhalter — Repo oder Architektur-Übersicht]_

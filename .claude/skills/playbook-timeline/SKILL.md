---
name: playbook-timeline
description: "Wenn der Nutzer wissen will, wie eine andere Firma gewachsen ist und was die eigene Firma davon diesen Monat umsetzen kann: verbindet das Playbook (was die Firma getan hat, via reverse-engineer-marketing) mit Reaktionen aus dem Internet (via Agent Reach) zu einer Zeitleiste und liefert die drei besten Playbooks als Schritt-für-Schritt-Plan mit Bauauftrag für Claude Code."
metadata:
  version: 1.0.0
---

# Playbook-Zeitleiste

Ablauf nach dem Reel von Titus Harmann (Marketing-Skills + Agent Reach).

## Voraussetzungen
- Skill `reverse-engineer-marketing` (liegt in `.claude/skills/`, aus coreyhaines31/marketingskills, MIT).
- Agent Reach (Panniantong/Agent-Reach, MIT) für Reaktionen aus X, Reddit, YouTube usw.
  Installation laut dessen README, z. B. `pip install` aus dem Repo. Ist es nicht installiert: Nutzer fragen,
  nicht stillschweigend installieren, und notfalls mit normaler Websuche arbeiten (das kenntlich machen).

## Eingaben (fehlende kurz erfragen)
1. Name der Firma/des Wettbewerbers, den man analysieren will.
2. Eigene Firma: Angebot, Zielgruppe, Team/Budget für diesen Monat.

## Schritte
1. **Playbook:** `reverse-engineer-marketing` für die Zielfirma ausführen: datiertes Protokoll ihrer Schritte.
2. **Reaktionen:** Mit Agent Reach im Internet suchen, wie Leute reagiert haben (Posts, Threads, Kommentare, Videos), jeweils mit Datum und Quelle.
3. **Zusammenführen:** Beides zu einer Zeitleiste vereinen: Datum | Aktion der Firma | Reaktion | Quelle.
4. **Sortieren:** Nach dem, was die eigene Firma diesen Monat umsetzen kann (Aufwand, Budget, Wirkung).
5. **Ergebnis:** Die drei besten Playbooks als Schritt-für-Schritt-Plan. Jedes endet mit einem **Bauauftrag**:
   eine konkrete Aufgabe (Dateien/Seiten/Skripte), die Claude Code sofort starten kann.

## Regeln
- Nur belegte Aussagen; jede Zeile mit Quelle. Vermutungen als solche kennzeichnen.
- Ausgabe auf Deutsch.
- Keine privaten Daten Dritter sammeln; nur öffentliche Inhalte.

## Erfahrungen aus dem ersten Test (Cloud-Sandbox)
- Agent Reach lässt sich per `python3 -m venv v && v/bin/pip install ./Agent-Reach` installieren (Befehl `agent-reach`).
- In der Cloud-Sandbox sind Reddit/X und die Exa-Websuche vom Proxy blockiert (403). Dann auf die eingebaute Websuche ausweichen
  und im Ergebnis vermerken, dass Reaktionen nur aus Sekundärquellen stammen.
- Für volle Reichweite Agent Reach lokal auf dem eigenen Rechner nutzen (dort mit Login für X/Reddit).

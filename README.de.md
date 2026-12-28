# useme - ein Claude-Code-Plugin für Freelancer

🇬🇧 [English](README.md) · 🇵🇱 [Polski](README.pl.md) · 🇩🇪 Deutsch

Ein [Claude-Code](https://code.claude.com)-Plugin, das bei der Auftragssuche auf der polnischen Plattform [Useme](https://useme.com) hilft: Es schätzt den Preis, schlägt Urheberrechtsregelung und Lieferzeit vor, entwirft Angebote und füllt das Formular aus. **Ohne deine Zustimmung wird nichts gesendet.**

> Inoffizielles Projekt, nicht mit Useme verbunden. Status: **früh, experimentell**. Getestet beim Durchsuchen von Aufträgen, bei der Preisschätzung und bei Angebotsentwürfen; das Absenden über das Formular erfordert immer deine Bestätigung.

## Funktionen

- **Kriterien per Gespräch ändern.** Du sagst „nur Python-Aufträge über 800 PLN“, und Claude speichert das in `~/.claude/useme/criteria.json`.
- **Einrichtung aus Lebenslauf und GitHub.** Das Plugin erstellt einen Katalog deiner Projekte (nur Fakten, jeweils mit Angabe der Sicherheit) und legt ihn dir zur Freigabe vor.
- **Preis für den gesamten Auftrag**, denn so arbeitet Useme: Einschätzung des Aufwands, Marktspanne, Preis und optionaler Rabatt in vernünftigem Rahmen.
- **Urheberrechtsregelung und Lieferzeit** passend zu deinen Vorgaben und zur Beschreibung des Auftrags.
- **Natürlich klingende Angebote**: kurz, ausgehend vom Problem des Kunden, mit einem passenden Beispiel und einer Frage am Ende.
- **Sparsames Durchsuchen**: zuerst einfaches Laden der Seite, der Browser nur für Formular, Anmeldung oder wenn die Seite einfache Anfragen blockiert (oder auf deinen Wunsch).
- **Profilaktualisierung** nach Änderungen auf GitHub oder im Lebenslauf (`/useme:useme-profil`) mit einer Vorher-nachher-Tabelle zur Freigabe.
- **Nachfragen statt raten**: Preise, Fristen und deine Erfahrung werden nie erfunden.

## Installation

Füge dieses Repository nach der offiziellen Anleitung als Plugin in Claude Code hinzu: https://code.claude.com/docs/en/plugins. Die Plugin-ID ist `useme`, das Repository `TechniKsawery/useme-plugin`. Nach Änderungen an den Dateien werden die Plugins in der Sitzung mit `/reload-plugins` neu geladen.

## Verwendung

| Befehl | Wirkung |
|---|---|
| `/useme:useme-kryteria` | zeigt und ändert die Kriterien |
| `/useme:useme-szukaj` | sucht Aufträge, schätzt Preise und entwirft Angebote |
| `/useme:useme-profil` | aktualisiert Profil und Projektkatalog aus GitHub und Lebenslauf |

Der Skill startet auch von selbst, wenn du etwa „Finde mir Aufträge auf Useme“ schreibst.

Beispiel:

```text
Nutze den Skill useme. Finde 2-3 offene IT-Aufträge, schätze den Aufwand, berechne jeweils einen Gesamtpreis und entwirf Angebote. Sende nichts ab.
```

Die Anweisungen des Skills sind auf Polnisch geschrieben. Am besten funktioniert er daher mit polnischen Aufträgen und Gesprächen.

## Sicherheit und Regeln

- **Standardmäßig `auto_send: false`**: Vor „Senden“ siehst du eine Zusammenfassung (Preis, Tage, Rechte, Text) und musst sie freigeben.
- Preis, Frist und Rabatt stammen von dir, aus den gespeicherten Kriterien oder sind deutlich als Schätzung gekennzeichnet, die auf deine Bestätigung wartet.
- Der Skill erfindet keine Projekte oder Kenntnisse. Angaben im Angebot kommen nur aus dem freigegebenen Katalog.
- Verbietet ein Auftrag mit KI geschriebene Angebote, füllt der Skill das Formular nicht mit fertigem Text aus, sondern gibt dir Stichpunkte für dein eigenes Angebot.
- Er gibt nie Passwörter ein; du meldest dich selbst an.
- **Für die Einhaltung der Nutzungsbedingungen von Useme bist du verantwortlich.** Das Plugin darf nicht für massenhafte Angebote verwendet werden.

## Daten und Datenschutz

- Kriterien, Lebenslaufdaten und Projektkatalog liegen **lokal** in `~/.claude/useme/criteria.json`, außerhalb des Repositorys. Diese Datei nicht committen. Das Plugin hat keinen Server und keine Telemetrie, der Autor erhält keine deiner Daten.
- **Externe Dienste, mit denen das Plugin kommuniziert:** `useme.com` (Lesen der Auftragsseiten; Absenden von Angeboten *nur nach deiner Freigabe*, über deinen eigenen angemeldeten Browser) und `github.com` (Lesen deines öffentlichen Profils und deiner Repositorys). Sonst nichts.
- Passwörter und Zahlungsdaten werden nie abgefragt oder gespeichert; du meldest dich selbst an.
- Einzelheiten: [PRIVACY.md](PRIVACY.md) · Nutzungsbedingungen: [TERMS.md](TERMS.md)

## Einschränkungen

- Useme blockiert manche einfachen Anfragen; der Skill wechselt dann in den Browser (benötigt die Claude-Browsererweiterung und eine angemeldete Sitzung).
- Das Formular von Useme ändert sich, deshalb liest der Skill die Seite live, statt sich auf feste Selektoren zu verlassen.
- Ohne Zugriff auf dein Home-Verzeichnis (z. B. in einer Cloud-Sitzung) bleiben die Kriterien nicht zwischen Sitzungen erhalten.
- Preise sind Schätzungen eines Modells, kein Orakel. Prüfe sie.

## Struktur

```text
.claude-plugin/   plugin.json, marketplace.json
commands/         useme-kryteria, useme-szukaj, useme-profil
skills/useme/     SKILL.md, criteria.template.json
```

## Lizenz

MIT, siehe [LICENSE](LICENSE). Datenschutz: [PRIVACY.md](PRIVACY.md). Nutzungsbedingungen: [TERMS.md](TERMS.md).

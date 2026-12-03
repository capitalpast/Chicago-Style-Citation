# Chicago-Style-Citation

Ein Claude-Skill, der aus einer eingefügten **Datei, einem Link, einem Foto/Screenshot oder kopiertem Text** korrekte Zitate im **Chicago-Stil (Chicago Manual of Style, 18. Auflage)** erzeugt:

- **Notes-Bibliography:** Fußnote, Kurzfußnote, Bibliografieeintrag
- **Author-Date:** Klammerverweis im Text, Eintrag im Literaturverzeichnis

Abgedeckt sind Bücher, Sammelbände, Kapitel, Übersetzungen, E-Books, Zeitschriften-, Zeitungs- und Magazinartikel, Rezensionen, Interviews, Hochschulschriften, Webseiten, Videos, Social Media, persönliche Mitteilungen, Primärquellen und Archivgut (Briefe, Fotos, Karten, Tonaufnahmen, Filme, historische Zeitungen, Regierungsdokumente) sowie KI-generierte Inhalte.

## Grundlagen

1. [Chicago Manual of Style – Citation Quick Guide](https://www.chicagomanualofstyle.org/tools_citationguide.html)
2. [Library of Congress – Citing Primary Sources, Chicago](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/)
3. [Berlin Universities Publishing – KI-Handreichung, Chicago](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)

Die ausführliche Herleitung mit allen Belegen steht in [`docs/recherchebericht-chicago-regeln.md`](docs/recherchebericht-chicago-regeln.md), die Rohnotizen in [`docs/recherche-notizen/`](docs/recherche-notizen/).

## Aufbau

```
.claude/skills/chicago-citation/SKILL.md   Der Skill (Regeln, Muster, Ablauf)
docs/recherchebericht-chicago-regeln.md     Recherchebericht (Deutsch)
docs/recherche-notizen/                     Notizen zu den drei Quellen
```

## Benutzung

**In Claude (claude.ai / Desktop-App):** Den Skill `chicago-citation` in den Einstellungen unter *Skills* speichern (oder den Inhalt von `SKILL.md` als Projektanweisung in ein Claude-Projekt kopieren). Danach einfach eine Quelle in den Chat geben, z. B.:

- „Zitiere das: https://doi.org/10.1086/690235“
- ein Foto der Titelseite eines Buchs plus „Seite 45“
- eine PDF-Datei
- kopierter Katalogeintrag eines Archivs

**In Claude Code:** Im Repo-Ordner starten; der Skill unter `.claude/skills/` wird automatisch erkannt.

Optionen, die man dazuschreiben kann: „nur Fußnote“, „nur Author-Date“, „17. Auflage“, „deutsche Arbeit“, „für BUP“ (mit KI-Offenlegungsabsatz), „sortiertes Literaturverzeichnis“.

## Hinweise und offene Punkte

Die offiziellen Unterseiten des CMOS Quick Guide (18. Auflage) liegen hinter einem Login. Einige Formen sind deshalb aus Bibliotheksleitfäden und den offiziellen Änderungsregeln abgeleitet. Mit CMOS-Online-Zugang lohnt ein Abgleich dieser Punkte:

- Fußnote bei drei Personen: alle Namen oder „Keng et al.“ (der Skill nutzt „et al.“ nach §13.23)
- Komma vor „et al.“ in der Bibliografie
- Zeitschrift im Literaturverzeichnis: `111, no. 2: 165–76` oder `111 (2): 165–76`
- Wortlaut §14.112 (KI) und §14.119–14.130 (Archivgut)

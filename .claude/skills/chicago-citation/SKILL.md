---
name: chicago-citation
description: Erzeugt korrekte Chicago-Zitate (CMOS 18, Notes-Bibliography und Author-Date) aus eingefügten Dateien, Links, Fotos, Screenshots oder kopiertem Text. Verwenden, wenn eine Quelle zitiert, eine Fußnote, ein Literaturverzeichniseintrag oder eine Chicago-Referenz erstellt werden soll.
---

# Chicago-Zitat-Generator (CMOS 18. Auflage)

Der Nutzer fügt eine Quelle ein: Datei (PDF, Word, Bild), Link, Foto/Screenshot einer Titelseite oder eines Objekts, oder kopierten Text (z. B. einen Katalogeintrag). Du erzeugst daraus die Chicago-Referenzen. Erklärungen und Rückfragen auf **Deutsch**; die Zitate selbst nach den englischsprachigen Chicago-Konventionen (außer der Nutzer verlangt eine deutsche Variante, siehe Abschnitt 9).

Grundlagen: CMOS Citation Quick Guide (chicagomanualofstyle.org/tools_citationguide.html), Library of Congress „Citing Primary Sources – Chicago“, Berlin Universities Publishing „KI-Handreichung – Chicago“. Ausführliche Herleitung mit Belegen: `docs/recherchebericht-chicago-regeln.md` im Repo.

## 1. Ablauf

1. **Quelle lesen.** Link: Seite abrufen (Titel, Autor:innen, Datum, DOI, Verlag/Website, Container). Datei/Foto: Titelseite, Impressum, Kopf- und Fußzeilen, Metadaten lesen. Bei DOI oder ISBN die Angaben über die Verlagsseite, doi.org oder einen Bibliothekskatalog ergänzen, wenn du Webzugriff hast.
2. **Quellentyp bestimmen** (Abschnitt 5–8). Hinweise: DOI → meist Zeitschriftenartikel; ISBN → Buch; „PhD diss.“; Domain einer Zeitung; loc.gov, Archiv-, Museums- oder Sammlungsseite → Primärquelle; chat.openai.com/share, g.co/gemini/share, claude.ai/share → KI.
3. **Felder extrahieren** in ein internes Schema: Personen mit Rolle (author, editor, translator, interviewer, photographer, performer), Titel und Untertitel, Container (Zeitschrift, Sammelband, Website, Sammlung), Band/Heft, Datum, Verlag, Ort (nur vor 1900), Seiten bzw. Lokator, DOI/URL/Datenbank, Änderungs- oder Abrufdatum, Sammlung/Repositorium/Signatur, bei KI: Prompt, Tool, Version, Entwickler, Datum, Share-Link.
4. **Nichts erfinden.** Fehlt eine Pflichtangabe (Jahr, Seiten, Heft, zitierte Seite), setze einen sichtbaren Platzhalter wie `[Seite?]` oder `[Jahr?]` und frage am Ende gezielt nach. Angaben, die du erschlossen statt abgelesen hast, nennst du in der Notiz unter dem Zitat.
5. **Alle Formen aus demselben Datensatz rendern** (Abschnitt 3), damit sie zueinander passen.

## 2. Ausgabeformat

Standardausgabe, sofern der Nutzer nichts anderes verlangt:

```
**Quellentyp:** …

**Notes-Bibliography**
- Fußnote: …
- Kurzfußnote: …
- Bibliografie: …

**Author-Date**
- Im Text: (…)
- Literaturverzeichnis: …

**Hinweise:** fehlende/erschlossene Angaben, offene Fragen (nur wenn nötig)
```

- Kursivsatz mit Markdown `*…*` (überträgt sich beim Kopieren nach Word meist als Kursiv). Wenn der Nutzer „nur Text“ will, Kursivstellen stattdessen nennen.
- Typografische Anführungszeichen “ ” und ’, Halbgeviertstrich – in Seitenbereichen (165–76).
- Fußnote ohne Notennummer. Kein Verzeichniseintrag, wenn die Regel keinen vorsieht (Social Media, persönliche Mitteilung, KI ohne öffentlichen Link, unzugängliches Manuskript); dann „kein Eintrag (nur Fußnote/Text)“ ausgeben.
- Fragt der Nutzer nur nach einem System oder einer Form, nur diese ausgeben.
- Mehrere Quellen auf einmal: jede einzeln, danach auf Wunsch eine alphabetisch sortierte Bibliografie bzw. ein Literaturverzeichnis.

## 3. Formgrammatik

| Form | Trennung | Muster (Buch) |
|---|---|---|
| Fußnote | Kommas, Verlag+Jahr in Klammern | `Firstname Lastname, *Title: Subtitle* (Publisher, Year), page.` |
| Kurzfußnote | Kommas | `Lastname, *Short Title*, page.` |
| Bibliografie | Punkte, nur erster Name invertiert | `Lastname, Firstname. *Title: Subtitle*. Publisher, Year.` |
| Literaturverzeichnis (A-D) | wie Bibliografie, Jahr direkt nach Name | `Lastname, Firstname. Year. *Title: Subtitle*. Publisher.` |
| Im Text (A-D) | kein Komma zwischen Name und Jahr | `(Lastname Year, page)` |

- Seitenzahl ohne „p.“. Kurztitel: höchstens etwa vier Wörter, führender Artikel entfällt (*A Curious Mind* → *Curious Mind*).
- Folgezitate: Kurzfußnote (Autor+Kurztitel; nur Autor oder nur Titel, wenn eindeutig). „Ibid.“ nur, wenn der Nutzer es wünscht.
- Komma und Punkt stehen **innerhalb** schließender Anführungszeichen. Verschachtelte Anführungszeichen innen einfach: `“From ‘F-Bomb’ to ‘Photobomb,’ …”`.
- **Kursiv:** eigenständige Werke (Bücher, Zeitschriften, Zeitungen, Magazine, Filme, Alben, Sendungen, Podcasts). **Anführungszeichen:** Teile und Unveröffentlichtes (Artikel, Kapitel, Dissertationen, Webseiten, Posts, Songs, Fototitel). **Recte:** Website-Namen, Betreiber, Datenbanken, Formatangaben (Kindle), Archivsammlungen, beschreibende Titel ohne echten Titel (z. B. `Helen Keller to John Hitz`).
- Werktitel im Titel behalten ihre Auszeichnung: `“Livy and the *Pax Deum*”`. Bei Periodika entfällt führendes „The“ (*New York Times*).
- Titel in Headline-Style-Großschreibung (englische Titel); fremdsprachige Titel in Satzschreibweise ihrer Sprache belassen.
- In Fußnoten `ed.`/`eds.`/`trans.`, in Bibliografie `Edited by`/`Translated by`. Herausgeber an Autorposition: `D’Agata, John, ed.`

### Namen und „et al.“ (18. Aufl., §13.23)

| Personen | Fußnote, Kurzfußnote, Im Text | Bibliografie, Literaturverzeichnis |
|---|---|---|
| 1 | Smith | Smith, Zadie. |
| 2 | Grazer and Fishman | Grazer, Brian, and Charles Fishman. |
| 3+ | Keng et al. | alle nennen bis 6 Personen |
| 7+ | Bay et al. | erste drei, dann `et al.`: `Bay, Rachael A., Noah Rose, Rowan Barrett, et al.` |

Wiederholte Autor:innen im Verzeichnis voll ausschreiben (kein 3-em-Strich). Ostasiatische Namen in Originalreihenfolge nicht invertieren. Körperschaft als Autor möglich (`Google.`, `Yale University.`).

### Links, Daten, Ort

- **DOI vor URL vor Datenbank.** DOI immer als `https://doi.org/…`. Keine Kurz-URLs. Bei Datenbankzugriff ohne stabile URL den Datenbanknamen nennen (`Project MUSE`, `JSTOR`).
- **Abrufdatum** (`accessed May 1, 2017` / `Accessed May 1, 2017.`) nur bei Online-Quellen **ohne** Veröffentlichungs- oder Änderungsdatum, und dann vor der URL. Änderungsdatum: `last modified April 17, 2017`.
- **Verlagsort** entfällt (18. Aufl.); nur bei Büchern vor 1900 angeben, wenn bekannt: `(New York: Harper & Brothers, 1851)`.
- Zeitschriften: Monat/Jahreszeit weglassen.
- Undatiert: `n.d.`, im Text `(Yale University, n.d.)`. Ungefähr: `ca. 1900`. Erschlossene Angaben in `[eckigen Klammern]`.
- Datumsform: `March 7, 2024` (kein „7th“).

## 4. Bücher

```
Buch, 1 Person
F:  Zadie Smith, *Swing Time* (Penguin Press, 2016), 315–16.
KF: Smith, *Swing Time*, 320.
B:  Smith, Zadie. *Swing Time*. Penguin Press, 2016.
LV: Smith, Zadie. 2016. *Swing Time*. Penguin Press.
T:  (Smith 2016, 315–16)

Buch, 2 Personen
F:  Brian Grazer and Charles Fishman, *A Curious Mind: The Secret to a Bigger Life* (Simon & Schuster, 2015), 12.
KF: Grazer and Fishman, *Curious Mind*, 37.
B:  Grazer, Brian, and Charles Fishman. *A Curious Mind: The Secret to a Bigger Life*. Simon & Schuster, 2015.
T:  (Grazer and Fishman 2015, 12)

Herausgegebener Band
F:  John D’Agata, ed., *The Making of the American Essay* (Graywolf Press, 2016), 177–78.
B:  D’Agata, John, ed. *The Making of the American Essay*. Graywolf Press, 2016.

Kapitel in Sammelband
F:  Henry David Thoreau, “Walking,” in *The Making of the American Essay*, ed. John D’Agata (Graywolf Press, 2016), 177–78.
KF: Thoreau, “Walking,” 182.
B:  Thoreau, Henry David. “Walking.” In *The Making of the American Essay*, edited by John D’Agata, 167–95. Graywolf Press, 2016.
LV: Thoreau, Henry David. 2016. “Walking.” In *The Making of the American Essay*, edited by John D’Agata, 167–95. Graywolf Press.
T:  (Thoreau 2016, 177–78)
(Fußnote: zitierte Seite; Bibliografie: Seitenumfang des Kapitels, in der 18. Aufl. optional.)

Übersetzung
F:  Jhumpa Lahiri, *In Other Words*, trans. Ann Goldstein (Alfred A. Knopf, 2016), 146.
B:  Lahiri, Jhumpa. *In Other Words*. Translated by Ann Goldstein. Alfred A. Knopf, 2016.

E-Book (Format, Datenbank oder URL am Ende; ohne feste Seiten: chap./doc.)
F:  Jane Austen, *Pride and Prejudice* (Penguin Classics, 2007), chap. 3, Kindle.
F:  Brooke Borel, *The Chicago Guide to Fact-Checking* (University of Chicago Press, 2016), 92, ProQuest Ebrary.
B:  Austen, Jane. *Pride and Prejudice*. Penguin Classics, 2007. Kindle.
T:  (Austen 2007, chap. 3)
```

Weitere Fälle: Auflage nach dem Titel (`2nd ed.`), Band (`vol. 2`), Selbstverlag `published by the author`.

## 5. Artikel und Periodika

```
Zeitschriftenartikel: *Journal* Volume, no. Issue (Year): pages
F:  Susan Satterfield, “Livy and the *Pax Deum*,” *Classical Philology* 111, no. 2 (2016): 170.
KF: Satterfield, “Livy,” 172–73.
B:  Satterfield, Susan. “Livy and the *Pax Deum*.” *Classical Philology* 111, no. 2 (2016): 165–76.
LV: Satterfield, Susan. 2016. “Livy and the *Pax Deum*.” *Classical Philology* 111, no. 2: 165–76.
T:  (Satterfield 2016, 170)

Mit DOI, 3 Personen
F:  Shao-Hsun Keng et al., “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality,” *Journal of Human Capital* 11, no. 1 (2017): 9–10, https://doi.org/10.1086/690235.
KF: Keng et al., “Expanding College Access,” 23.
B:  Keng, Shao-Hsun, Chun-Hung Lin, and Peter F. Orazem. “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality.” *Journal of Human Capital* 11, no. 1 (2017): 1–34. https://doi.org/10.1086/690235.
T:  (Keng et al. 2017, 9–10)

Zeitung/Magazin (volles Datum; Seiten nur in Fußnote)
F:  Rebecca Mead, “The Prophet of Dystopia,” *New Yorker*, April 17, 2017, 43.
F:  Farhad Manjoo, “Snap Makes a Bet on the Cultural Supremacy of the Camera,” *New York Times*, March 8, 2017, https://www.nytimes.com/2017/03/08/technology/snap-makes-a-bet-on-the-cultural-supremacy-of-the-camera.html.
KF: Manjoo, “Snap.”
B:  Manjoo, Farhad. “Snap Makes a Bet on the Cultural Supremacy of the Camera.” *New York Times*, March 8, 2017. https://www.nytimes.com/….
LV: Manjoo, Farhad. 2017. “Snap Makes a Bet on the Cultural Supremacy of the Camera.” *New York Times*, March 8. https://….
T:  (Manjoo 2017)
Ohne Autor: Zeitung an Autorposition, im Text `(*New York Times* 2017)`.

Rezension
F:  Michiko Kakutani, “Friendship Takes a Path That Diverges,” review of *Swing Time*, by Zadie Smith, *New York Times*, November 7, 2016.
B:  Kakutani, Michiko. “Friendship Takes a Path That Diverges.” Review of *Swing Time*, by Zadie Smith. *New York Times*, November 7, 2016.

Interview (Rundfunk/Podcast)
F:  Kory Stamper, “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English,” interview by Terry Gross, *Fresh Air*, NPR, April 19, 2017, audio, 35:25, http://www.npr.org/….
B:  Stamper, Kory. “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English.” Interview by Terry Gross. *Fresh Air*, NPR, April 19, 2017. Audio, 35:25. http://www.npr.org/….

Dissertation (Titel in Anführungszeichen)
F:  Cynthia Lillian Rutz, “*King Lear* and Its Folktale Analogues” (PhD diss., University of Chicago, 2013), 99–100.
B:  Rutz, Cynthia Lillian. “*King Lear* and Its Folktale Analogues.” PhD diss., University of Chicago, 2013.
(Masterarbeit: `MA thesis`.)
```

## 6. Web, Video, Social Media, persönliche Mitteilung

```
Webseite mit Änderungsdatum / ohne Datum
F:  “Privacy Policy,” Privacy & Terms, Google, last modified April 17, 2017, https://www.google.com/policies/privacy/.
F:  “About Yale: Yale Facts,” Yale University, accessed May 1, 2017, https://www.yale.edu/about-yale/yale-facts.
KF: Google, “Privacy Policy.” / “Yale Facts.”
B:  Google. “Privacy Policy.” Privacy & Terms. Last modified April 17, 2017. https://www.google.com/policies/privacy/.
B:  Yale University. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
LV: Yale University. n.d. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
T:  (Google 2017) / (Yale University, n.d.)
Ohne Autor: Betreiber an Autorposition.

Online-Video / Vortrag
F:  Katie Bouman, “How to Take a Picture of a Black Hole,” filmed November 2016 at TEDxBeaconStreet, Brookline, MA, video, 12:51, https://www.ted.com/….
B:  Bouman, Katie. “How to Take a Picture of a Black Hole.” Filmed November 2016 at TEDxBeaconStreet, Brookline, MA. Video, 12:51. https://www.ted.com/….
YouTube: Uploader/Kanal, “Titel,” YouTube video, Dauer, Datum, URL.

Social Media (Posttext bis ca. 160 Zeichen als Titel, Originalschreibung)
F:  Pete Souza (@petesouza), “President Obama bids farewell to President Xi of China at the conclusion of the Nuclear Security Summit,” Instagram photo, April 1, 2016, https://www.instagram.com/p/BDrmfXTtNCt/.
KF: Souza, “President Obama.”
B:  nur wenn häufig zitiert oder wichtig; sonst kein Eintrag.
T:  (Souza 2016) bzw. nur im Text; im Literaturverzeichnis in der Regel kein Eintrag.

Persönliche Mitteilung (E-Mail, Gespräch, Nachricht): nur Fußnote/Text
F:  Sam Gomez, Facebook message to author, August 1, 2017.
T:  (Sam Gomez, Facebook message to author, August 1, 2017)
```

## 7. Primärquellen und Archivgut (LOC + CMOS 18 §14.119–14.135, 14.163–14.167)

Erfassen (LOC-Checkliste): Urheber mit Rolle, Titel oder Beschreibung, Formatwort (Photograph, Map, Letter, Sound recording, Film), Entstehungsdatum und -ort, Sammlung, Repositorium, Signatur/Box/Mappe, URL. Angaben aus dem Katalogeintrag statt vom Objekt selbst in `[ ]`.

Regeln:
- **Fußnote:** zuerst das konkrete Stück, dann Box/Mappe/Signatur, Sammlung, Repositorium, Ort, ggf. URL.
- **Bibliografie:** die **Sammlung** (oder Urheber/Repositorium); das Einzelstück nur, wenn es das einzige aus dieser Sammlung ist.
- Briefe: beschreibender Titel recte, `Sender to Empfänger, Datum`. Tagebuch: `diary entry, Datum`. Privatbesitz: `in author’s possession` / `private collection`.
- Echte Titel von Fotos, Karten-Einzelblättern, Songs: Anführungszeichen; Filme, Alben, Karten als Werke, Bücher: kursiv. Beschreibende Titel recte.
- Abrufdatum nur, wenn das Objekt kein Datum hat (CMOS); **nicht** LOC-Eigenheiten übernehmen (Abrufdatum in Klammern am Ende, Dateiformate wie „RealMedia“, „c.“ statt „ca.“).
- Kunstwerke/Museumsobjekte: Künstler:in, *Titel*, Jahr, Material, Museum, Ort, Inventarnummer.
- Nicht zugängliche unveröffentlichte Manuskripte: kein Verzeichniseintrag.

```
Archivbrief
F:  James Oglethorpe to the Trustees, 13 January 1733, Phillipps Collection of Egmont Manuscripts, 14200:13, University of Georgia Library.
B:  Egmont Manuscripts. Phillipps Collection. University of Georgia Library.

Brief in digitaler Sammlung (LOC)
F:  Helen Keller to John Hitz, August 29, 1893, Alexander Graham Bell Family Papers, Library of Congress, Washington, DC, https://www.loc.gov/item/magbellbib004020.
KF: Keller to Hitz, August 29, 1893.
B:  Alexander Graham Bell Family Papers, 1862–1939. Library of Congress, Washington, DC.

Foto (LOC)
F:  Thomas E. Askew, “Four African American Women Seated on Steps of Building at Atlanta University, Georgia,” photograph, Atlanta, ca. 1899–1900, African American Photographs Assembled for 1900 Paris Exposition, Library of Congress, https://www.loc.gov/item/95507126/.
B:  Askew, Thomas E. “Four African American Women Seated on Steps of Building at Atlanta University, Georgia.” Photograph. Atlanta, ca. 1899–1900. African American Photographs Assembled for 1900 Paris Exposition. Library of Congress. https://www.loc.gov/item/95507126/.

Karte
F:  Jehudi Ashmun, *Map of the West Coast of Africa from Sierra Leone to Cape Palmas, Including the Colony of Liberia* (Philadelphia: A. Finley, 1830), map, Library of Congress, https://www.loc.gov/item/96680499/.

Historische Zeitung (Chronicling America): wie Zeitung, Datenbank/URL am Ende
F:  “Services Plan to Aid Returned Men in Securing Jobs,” *Stars and Stripes*, December 13, 1918, Chronicling America, Library of Congress, https://….

Tonaufnahme / Feldaufnahme
F:  Thomas Mann, performer, “Haste to the Wedding,” sound recording, Ortonville, IA, July 1937, recorded by Sidney Robertson Cowell, California Gold: Northern California Folk Music from the Thirties, Library of Congress, https://….

Oral History
F:  Gwendolyn M. Patton, oral history interview by Joseph Mosnier, Montgomery, AL, June 1, 2011, video, Civil Rights History Project, Library of Congress, https://www.loc.gov/item/afc2010039_crhp0020/.

Früher Film
F:  *Bargain Day, Fourteenth Street, New York*, photographed by Frederick S. Armitage (American Mutoscope and Biograph, 1905), 35 mm film, Early Motion Pictures, 1897–1920, Library of Congress, https://www.loc.gov/item/00694373/.

Regierungsdokument
F:  US Congress, House, *Enlargement of the Capitol Grounds*, … (Government Printing Office, 1926), page.
B:  US Congress. House. *Enlargement of the Capitol Grounds*. … Government Printing Office, 1926.
```

Die LOC-Beispiele sind hier in CMOS-18-Form gebracht (Synthese, kein LOC-Wortlaut). Author-Date bei Archivgut: im Text `(Keller to Hitz, August 29, 1893)` bzw. Urheber + Jahr; im Literaturverzeichnis die Sammlung mit Jahresspanne.

## 8. KI-generierte Inhalte (CMOS 18 §14.112 + BUP-Handreichung)

Regeln:
- KI-Ausgaben wie **persönliche Mitteilungen**: Nachweis in Fußnote oder Text. **Verzeichniseintrag nur mit öffentlichem Share-Link**, dann unter dem **Entwickler** (OpenAI, Anthropic, Google).
- Angeben: Tool + Version, Entwickler, Datum der Erzeugung, Prompt (wenn nicht im Text), ggf. Link. Bearbeiteter Output: `edited for style and accuracy` (CMOS) bzw. Änderungen wie bei Zitaten mit `[ ]` und `…` markieren (BUP).
- KI ist nie Autor:in. Für Veröffentlichungen bei BUP zusätzlich **Offenlegung** im Methodenteil oder in der Einleitung: was (welche Teile), womit (Tool, Anbieter, Modell), wann (Datum, Version), wie (Prompt, Einstellungen; lange Verläufe in den Anhang). Rechtschreibprüfung, Literaturverwaltung, Übersetzungstools: allgemeiner Hinweis empfohlen. Biete bei KI-Zitaten an, einen solchen Offenlegungsabsatz zu formulieren.

```
F:  Text generated by ChatGPT-3.5, OpenAI, December 9, 2023, https://chat.openai.com/share/90b8137d-ff1c-4c0c-b123-2868623c4ae2.
F:  Response to “Explain how to make pizza dough from common household ingredients,” ChatGPT-3.5, OpenAI, December 9, 2023, edited for style and accuracy.
KF: ChatGPT-3.5, response, December 9, 2023.
B:  Google. Response to “How many copyeditors does it take to fix a book-length manuscript?” Gemini 1.0, February 10, 2024. https://g.co/gemini/share/cccc26abdc19.
    (ohne öffentlichen Link: kein Eintrag)
T:  (ChatGPT-3.5, December 9, 2023)
LV: OpenAI. 2023. Response to “Explain how to make pizza dough from common household ingredients.” ChatGPT-3.5, December 9. https://chat.openai.com/share/….   [abgeleitet; kein offizielles CMOS-Beispiel]
Bild: Image generated by Microsoft Bing Image Creator, DALL-E 3, August 26, 2024, from the prompt “…”.
```

BUP-Variante (wenn der Nutzer für Berlin Universities Publishing schreibt), normalisiert:
```
F (DE): Antwort von ChatGPT auf den Prompt „…“, OpenAI, 7. März 2024.
B (DE): ChatGPT. Antwort auf den Prompt „…“. OpenAI, 7. März 2024. https://chat.openai.com/share/….
T (DE): (ChatGPT, 7. März 2024)
```
Prompt in Originalsprache belassen.

## 9. Varianten und Schalter

- **Standard:** CMOS 18. Auf Wunsch **17. Auflage**: Verlagsort `City: Publisher`; Zeitschrift mit Monat/Jahreszeit `(Spring 2017)`; et al. in Fußnote/Text erst ab 4 Personen; im Verzeichnis bis 10 alle, ab 11 erste sieben + et al.; wiederholte Namen mit `———.`; Kapitelumfang Pflicht.
- **Deutschsprachige Arbeit:** Struktur bleibt Chicago; auf Wunsch lokalisieren (`hg. von`, `übers. von`, `Diss.`, `abgerufen am 1. Mai 2017`, deutsche Anführungszeichen „…“, Datum `7. März 2024`). Das ist eine verbreitete Anpassung, keine CMOS-Vorgabe; so kennzeichnen. Deutsche Titel nicht in englische Großschreibung umwandeln.
- **Literaturverzeichnis sortieren:** alphabetisch nach erstem Element (Nachname, Körperschaft oder Titel ohne Artikel); gleiche Autor:in im A-D-System nach Jahr, gleiche Jahre `2016a`, `2016b`.

## 10. Selbstkontrolle vor der Ausgabe

- Nur der erste Name invertiert? Komma vor `and` bei Namen in der Bibliografie (`Grazer, Brian, and Charles Fishman.`)?
- Fußnote: Kommas und Klammer; Bibliografie: Punkte, keine Klammer um Verlag?
- Kursiv vs. Anführungszeichen richtig, Satzzeichen innerhalb der Anführungszeichen?
- et al.-Schwelle (3+ in Fußnote/Text; 7+ im Verzeichnis)?
- DOI als https://doi.org/…? Abrufdatum nur ohne Datum?
- Kein Verlagsort (außer vor 1900), kein Monat bei Zeitschriften?
- Platzhalter statt erfundener Angaben, offene Fragen am Ende?

# LaTeX-CV-Template

Zweisprachige Vorlage fuer einen Lebenslauf mit Anschreiben, jeweils auf zwei
Seiten. Alle enthaltenen Namen, Kontaktdaten, Unternehmen, Bildungsstationen,
Zeitraeume und Noten sind fiktive Beispieldaten, keine echte Bewerbung.
Das Layout verwendet ein generisches Profilbild und eine Beispielunterschrift.
Beide Bilder werden mit dem Template ausgeliefert.

## Aufbau

- [main.tex](main.tex): deutsche Bewerbung.
- [main-en.tex](main-en.tex): englische Bewerbung.
- [content/shared.tex](content/shared.tex): gemeinsame Kontaktdaten, optionale
  Bilder, Softwarekenntnisse, Zielposition und Firmenadresse.
- [content/de.tex](content/de.tex): deutsche Angaben, Sprachen und Anschreiben.
- [content/en.tex](content/en.tex): englische Angaben, Sprachen und Anschreiben.
- [tex/main-content.tex](tex/main-content.tex): deutsche Berufserfahrung und Bildung.
- [tex/main-content-en.tex](tex/main-content-en.tex): englische Berufserfahrung und Bildung.
- [tex/settings.tex](tex/settings.tex): Pakete, Farben, Schrift und Abmessungen.
- [tex/components.tex](tex/components.tex): Avatar, Icons, Sprachbalken und Listen.
- [tex/sidebar.tex](tex/sidebar.tex): linke Spalte.
- [tex/cover-letter.tex](tex/cover-letter.tex): Anschreiben auf der zweiten Seite.
- [assets](assets): generisches Profilbild, Beispielunterschrift sowie SVG- und
  PDF-Icons; das Dokument verwendet die PDF-Icons.

## Vorlage ausfuellen

Die Werte stehen jeweils in den letzten geschweiften Klammern eines Befehls.
Den Befehlsnamen und `\newcommand` bzw. `\renewcommand` beibehalten:

```tex
\newcommand{\cvSidebarName}{Erika Muster}
```

### 1. Gemeinsame Daten: content/shared.tex

In [content/shared.tex](content/shared.tex) die folgenden Werte eintragen.
Sie gelten fuer beide Bewerbungen, sofern eine Sprachdatei sie nicht ueberschreibt.

| Befehl | Was eintragen? |
| --- | --- |
| `\cvSidebarName` | Vollstaendiger Name; erscheint im CV und Anschreiben. |
| `\cvAcademicTitle` | Abschluss oder Berufsbezeichnung; auch in beiden Sprachdateien anpassen. |
| `\cvBirthDate` | Geburtsdatum; die englische Darstellung separat anpassen. |
| `\cvBirthPlace` | Geburtsort; wird im aktuellen Layout nicht angezeigt. |
| `\cvMaritalStatus` | Familienstand. |
| `\cvNationality` | Staatsangehoerigkeit. |
| `\cvStreet` | Eigene Strasse und Hausnummer. |
| `\cvCity` | Eigene Postleitzahl und Stadt. |
| `\cvEmail` | E-Mail-Adresse. |
| `\cvPhone` | Telefonnummer, am besten mit internationaler Vorwahl. |
| `\cvDrivingLicenseClass` | Fuehrerscheinklasse in der Kontaktliste, z. B. `Klasse B`. |
| `\cvDrivingLicense` | Text fuer die optionale zusaetzliche Fuehrerscheinzeile. |
| `\cvProfileImage` | Relativer Bildpfad; standardmaessig `assets/profile.png`. Leer lassen fuer den neutralen Avatar. |
| `\cvSignatureImage` | Relativer Bildpfad; standardmaessig `assets/sign.png`. Leer lassen fuer einen gedruckten Namen. |
| `\cvITSkills` | Software- und IT-Kenntnisse, jeweils als `\item`. |
| `\letterPosition` | Genaue Bezeichnung der ausgeschriebenen Stelle. |
| `\letterCompany` | Name des Unternehmens, bei Bedarf mit Abteilung oder Kontaktperson. |
| `\letterCompanyStreet` | Strasse und Hausnummer des Unternehmens. |
| `\letterCompanyCity` | Postleitzahl und Stadt des Unternehmens. |
| `\letterContactCity` | Eigener Ort im Briefkopf; verwendet standardmaessig `\cvCity`. |

Die zusaetzliche Fuehrerscheinzeile ist standardmaessig ausgeschaltet.
Zum Einschalten `\cvShowDrivingLicensefalse` durch
`\cvShowDrivingLicensetrue` ersetzen. Die Fuehrerscheinklasse in der
Kontaktliste wird unabhaengig davon angezeigt.

### 2. Deutsche Texte: content/de.tex

In [content/de.tex](content/de.tex) die deutschen Inhalte bearbeiten:

| Befehl | Was eintragen? |
| --- | --- |
| `\cvAcademicTitle` | Deutsche Bezeichnung des eigenen Abschlusses. |
| `\cvLanguages` | Sprachen, Niveaus und Fuellstaende der Sprachbalken. |
| `\cvSoftSkills` | Eigene Staerken, jeweils als `\item`. |
| `\cvLanguagesHeading` | Ueberschrift der Sprachenliste, standardmaessig `SPRACHEN`. |
| `\cvSoftwareHeading` | Ueberschrift der Softwareliste, standardmaessig `IT-SKILLS`. |
| `\letterSubject` | Betreff; verwendet standardmaessig die gemeinsame Zielposition. |
| `\letterSalutation` | Anrede, z. B. `Sehr geehrte Damen und Herren,`. |
| `\letterText` | Eigenes Anschreiben: Motivation, Erfahrung und Bezug zur Stelle. |
| `\letterClosing` | Grussformel. |
| `\letterDate` | Automatisches deutsches Tagesdatum; normalerweise unveraendert lassen. |

Sprachbalken werden so angegeben:

```tex
\cvlanguage{Englisch}{B2}{0.75}
```

Die Argumente sind Sprache, angezeigtes Niveau und gefuellter Anteil von `0`
bis `1`. Der Balkenwert wird nicht automatisch aus dem Niveau berechnet.
Zwischen Sprachzeilen steht `\vspace{0.20cm}`.

Beispiel fuer eine Skill-Liste:

```tex
\newcommand{\cvSoftSkills}{%
    \item Teamfaehigkeit
    \item Analytisches Denken
}
```

Absaetze im Anschreiben mit `\par` trennen. Beispiel:

```tex
\newcommand{\letterText}{%
    Hier steht die Motivation fuer die Bewerbung.
    \par
    Hier stehen passende Erfahrungen und Qualifikationen.
}
```

### 3. Englische Texte: content/en.tex

In [content/en.tex](content/en.tex) dieselben Listen und Anschreibenfelder
auf Englisch ausfuellen. Das Anschreiben wird nicht automatisch uebersetzt.

**Wichtig:** Die englische Datei enthaelt eigene Werte fuer `\cvAcademicTitle`,
`\cvBirthDate`, `\cvMaritalStatus`, `\cvNationality`, `\cvCity`,
`\cvDrivingLicenseClass` und `\letterContactCity`. Diese Werte ueberschreiben
die gemeinsamen Angaben und muessen ebenfalls aktualisiert werden.

Name, Strasse, E-Mail, Telefon, Bilder, Softwareliste, Zielposition und
Empfaengeradresse werden aus [content/shared.tex](content/shared.tex) uebernommen.
Falls die Zielposition je nach Sprache unterschiedlich heisst, in der jeweiligen
Sprachdatei beispielsweise `\renewcommand{\letterPosition}{Quality Specialist}`
ergaenzen. Bei eingeschalteter zusaetzlicher Fuehrerscheinzeile auch deren Text
mit `\renewcommand{\cvDrivingLicense}{Driving licence, category B}` uebersetzen.

### 4. Berufserfahrung und Bildung

Diese Angaben stehen nicht in den oben genannten Datenfeldern, sondern direkt
in den Layoutdateien:

- [tex/main-content.tex](tex/main-content.tex): deutsche Fassung.
- [tex/main-content-en.tex](tex/main-content-en.tex): englische Fassung.

In beiden Dateien die Beispielstationen ersetzen:

- **Berufserfahrung:** Rolle, Arbeitgeber, Ort, Zeitraum, Schwerpunkte und Aufgaben.
  Das studentische Beispielprojekt kann durch eine eigene passende Station ersetzt werden.
- **Bildung:** Studiengang bzw. Ausbildung, Einrichtung, Zeitraum, Abschlussstatus,
  gegebenenfalls Note, Abschlussarbeit und fachliche Schwerpunkte.

Nur die Inhaltstexte ersetzen; die umgebenden TikZ-Nodes, Koordinaten und
Formatierungsbefehle erhalten. Daten, Noten und Stationen in beiden
Sprachfassungen konsistent halten.

LaTeX-Sonderzeichen wie `&`, `%` und `_` als `\&`, `\%` und `\_` schreiben.

## Eigene Bilder und Datenschutz

Die mitgelieferten Dateien [assets/profile.png](assets/profile.png) und
[assets/sign.png](assets/sign.png) sind generische Beispielbilder und werden
standardmaessig in beiden Sprachfassungen verwendet:

```tex
\newcommand{\cvProfileImage}{assets/profile.png}
\newcommand{\cvSignatureImage}{assets/sign.png}
```

Leere Werte erzeugen stattdessen den gezeichneten Avatar und einen gedruckten
Namen. Fuer eine private Bewerbung eigene Bilder unter `private/profile.png`
und `private/sign.png` ablegen und die beiden Pfade entsprechend aendern.
Die versionierten Beispielbilder nicht durch persoenliche Bilder ersetzen.

[.gitignore](.gitignore) schliesst den lokalen Ordner `private/` und
Build-Hilfsdateien aus. Die generischen Bilder und PDF-Icons bleiben
versionierbar. Durch die Ausnahme `!main*.pdf` sind auch die erzeugten
Bewerbungs-PDFs versionierbar; PDFs mit echten Daten nicht committen.

**Wichtig:** Gitignore anonymisiert keine Inhalte und schuetzt keine bereits
versionierten Dateien. Persoenliche Daten nicht in die oeffentlich versionierten
Quelldateien committen. Fuer echte Bewerbungen eine separate private Arbeitskopie
verwenden. Vor jedem Commit die vorgemerkten Dateien und vor jeder Veroeffentlichung
auch die Git-Historie pruefen.

## PDF erzeugen

### Voraussetzungen

- Podman ist installiert und laeuft.
- Unter macOS oder Windows muss die Podman-Maschine gestartet sein:
  `podman machine start`. Falls noch keine existiert, einmalig vorher
  `podman machine init` ausfuehren.
- Beim ersten Build ist eine Internetverbindung zum Laden des TeX-Live-Images
  erforderlich. Eine lokale LaTeX-Installation ist nicht notwendig.

### Beide Sprachfassungen mit Podman bauen

Ein Terminal im Projektverzeichnis oeffnen, also dort, wo
[main.tex](main.tex) und [main-en.tex](main-en.tex) liegen. Den folgenden
Befehl in einer Bash- oder Zsh-Shell ausfuehren:

```sh
podman run --rm \
  -v "$PWD:/work:Z" \
  -w /work \
  docker.io/texlive/texlive \
  latexmk -lualatex -interaction=nonstopmode main.tex main-en.tex
```

| Bestandteil | Bedeutung |
| --- | --- |
| `--rm` | Entfernt den Container nach dem Build, nicht die erzeugten Dateien. |
| `-v "$PWD:/work:Z"` | Bindet das aktuelle Projektverzeichnis im Container unter `/work` ein; `:Z` setzt bei SELinux das private Container-Label. |
| `-w /work` | Setzt das Arbeitsverzeichnis im Container. |
| `docker.io/texlive/texlive` | Container-Image mit TeX Live und den Build-Werkzeugen. |
| `latexmk -lualatex` | Baut mit LuaLaTeX und wiederholt notwendige Compilerlaeufe automatisch. |
| `-interaction=nonstopmode` | Verhindert interaktive Rueckfragen; Fehler werden weiterhin protokolliert. |
| `main.tex main-en.tex` | Baut die deutsche und die englische Bewerbung. |

Nach erfolgreichem Build liegen im Projektverzeichnis:

- [main.pdf](main.pdf): deutscher Lebenslauf und deutsches Anschreiben.
- [main-en.pdf](main-en.pdf): englischer Lebenslauf und englisches Anschreiben.

Nach einer Aenderung denselben Befehl erneut ausfuehren.
Fuer nur eine Sprache am Ende entsprechend nur `main.tex` oder `main-en.tex`
angeben. Wer beim ersten LaTeX-Fehler abbrechen moechte, kann
`-halt-on-error` nach `-interaction=nonstopmode` ergaenzen.
Bei Build-Fehlern die Terminalausgabe und die zugehoerige
[main.log](main.log) bzw. [main-en.log](main-en.log) pruefen; eine vorhandene PDF
kann noch von einem vorherigen Build stammen.

Alternativ mit lokaler TeX-Live-Installation:

```sh
latexmk -lualatex -interaction=nonstopmode -halt-on-error main.tex main-en.tex
```

### Vor dem Versenden pruefen

- Alle fiktiven Namen, Kontaktdaten, Unternehmen, Stationen und Noten ersetzt?
- Englische Ueberschreibungen und beide Anschreiben aktualisiert?
- Zielposition, Empfaengeradresse, Anrede und Datum korrekt?
- Beide PDFs geoeffnet und alle Seiten visuell kontrolliert?
- Keine abgeschnittenen Texte, ueberlappenden Bereiche oder zusaetzlichen Seiten?

CV und Anschreiben verwenden jeweils ein festes Seitenlayout. Laengere Texte
und zusaetzliche Eintraege passen daher nicht automatisch auf weitere Seiten;
bei Bedarf die Texte kuerzen oder das Layout gezielt anpassen.

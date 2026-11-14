# LaTeX-CV-Template

Zweisprachige Vorlage fuer einen Lebenslauf mit Anschreiben, jeweils auf zwei
Seiten. Alle enthaltenen Namen, Kontaktdaten, Unternehmen, Bildungsstationen,
Zeitraeume und Noten sind fiktive Beispieldaten, keine echte Bewerbung.
Das Layout verwendet einen neutralen Avatar und keine echte Unterschrift.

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
- [assets](assets): SVG- und PDF-Icons; das Dokument verwendet die PDF-Icons.

## Inhalte anpassen

Basisdaten in [content/shared.tex](content/shared.tex) bearbeiten. Die jeweiligen
Sprachdateien ueberschreiben sprachabhaengige Angaben. Berufserfahrung, Bildung
und Anschreiben in beiden Sprachfassungen konsistent halten.
Vor einer Bewerbung alle Beispieldaten ersetzen, insbesondere Kontaktdaten,
Zielposition und Empfaengeradresse.

Sprachbalken werden in den Sprachdateien so angegeben:

```tex
\cvlanguage{Englisch}{B2}{0.75}
```

Das letzte Argument ist der gefuellte Anteil von `0` bis `1`.
Soft Skills und IT-Skills sind `\item`-Eintraege in `\cvSoftSkills` bzw.
`\cvITSkills`. Die zusaetzliche Fuehrerscheinzeile wird mit
`\cvShowDrivingLicensetrue` eingeschaltet.
LaTeX-Sonderzeichen wie `&`, `%` und `_` als `\&`, `\%` und `\_` schreiben.
Absaetze im Anschreiben mit `\par` trennen. Das Datum wird automatisch in der
jeweiligen Sprache erzeugt.

## Eigene Bilder und Datenschutz

Leere Werte fuer `\cvProfileImage` und `\cvSignatureImage` erzeugen den Avatar
und einen gedruckten Namen statt einer Unterschrift. Fuer eine private Bewerbung
koennen die Werte auf eigene Dateien zeigen, beispielsweise
`private/profile.png` und `private/sign.png`.

[.gitignore](.gitignore) schliesst [private](private), die lokalen Originalbilder
`assets/profile.png` und `assets/sign.png` sowie generierte Bewerbungs-PDFs und
Build-Hilfsdateien aus. Die PDF-Icons bleiben versioniert.
Ignorierte Originaldateien bleiben lokal erhalten und sind nicht anonymisiert.

**Wichtig:** Gitignore anonymisiert keine Inhalte und schuetzt keine bereits
versionierten Dateien. Persoenliche Daten nicht in die oeffentlich versionierten
Quelldateien committen. Fuer echte Bewerbungen eine separate private Arbeitskopie
verwenden. Vor jedem Commit die vorgemerkten Dateien und vor jeder Veroeffentlichung
auch die Git-Historie pruefen.

## PDF erzeugen

Alle Befehle aus dem Projektverzeichnis ausfuehren. Mit lokaler TeX-Live-Installation:

```sh
latexmk -lualatex -interaction=nonstopmode -halt-on-error main.tex main-en.tex
```

Alternativ mit laufendem Podman:

```sh
podman run --rm -v "$PWD:/work:Z" -w /work docker.io/texlive/texlive \
  latexmk -lualatex -interaction=nonstopmode -halt-on-error main.tex main-en.tex
```

Die Ergebnisse sind [main.pdf](main.pdf) und [main-en.pdf](main-en.pdf).
Bei laengeren Texten oder zusaetzlichen Eintraegen die Ausgabe visuell pruefen:
CV und Anschreiben verwenden jeweils ein festes Seitenlayout.

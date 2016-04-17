# Table of special characters with samples

Start every letter with a second-level heading (`##`)

Use a unique, short description of the letter as the heading. Use only lowercase letters and hyphens, no spaces (this makes it easy to link).

In the section use one bulleted `* ` list.

Every list item contains of a variable name (label) and one or more values, separated by colon `:`.

Multiple values are separated by semicolon `;`.

All variable names that have free text values must be suffixed with the [2-letter language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) in brackets, e.g. ` (en)`.

Upload all samples to the [`ocr-characters` folder of the ubma-screenshots project](https://github.com/UB-Mannheim/ubma-screenshots) and link them from there.

```
      Language
        /\
* Name (de): ae Ligatur
* Base Letter: a; e; ae
  \_______/    \  |  /
  Variable     Values
```

These variables are available (**required**):

* **`Transliteration`**: The Unicode letter or letter combination to use, as is
* **`Sample`**: One or more sample images, consisting of an `<a>` that links to the *landing page* that contains this sample and inside the link, an `<img>` with the actual letter. You can use [Markdown for this, if you wish](http://meta.stackexchange.com/a/38917/316303).
* **`Base Letter`**: A List of related letters, available in ASCII or Unicode (e.g. the unaccented version)
* **`Name (en|de)`**: Human readable name of the letter, qualified by language (for display)
* `Shortcut (Windows)`: Keyboard shortcut to produce the letter in Windows
* `Shortcut (Linux)`: Keyboard shortcut to produce the letter in Linux
* `Related`: Links to related entries in this page.
* `Notes (en|de)`: Notes, can include links

<!-- begin data -->

## e-with-tilde

* Base Letter: e
* Related: [e-with-macron](#e-with-macron)
* Name (de): Kleines e betont mit Tilde
* Name (en): Lowercase e stressed with tilde
* Sample: [![e-with-tilde](https://github.com/UB-Mannheim/ubma-screenshots/raw/ocr-characters/ocr-characters/e-with-tilde.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/11/)

## e-with-macron

* Base Letter: e
* Name (de): Kleines e betont mit Makron
* Name (en): Lowercase e stressed with macron
* Sample: ![e-with-macron](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/e-with-tilde.png)

## e-with-acute

* Base Letter: e
* Letter: é
* Name (de): Kleines e betont mit Akut
* Name (en): Lowercase e stressed with acute
* Sample: [![e-with-acute](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/e-with-acute.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (win): `[acute]`-`e`

## e-with-grave

* Base Letter: e
* Name (de): Kleines e betont mit Gravis
* Name (en): Lowercase e stressed with grave
* Notes (de):
* Sample:

## e-with-circumflex

* Base Letter: e
* Appearance: ê
* Name (de): Kleines e betont mit Circumflex
* Name (en): Lowercase e stressed with circumflex
* Sample: [![e-with-circumflex](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/e-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (linux): `^`-`e`
* Transliteration: 00EA

## e-with-caron

* Base Letter: e
* Name (de): Kleines e betont mit Hatschek
* Name (en): Lowercase e stressed with caron
* Notes (de): 
* Sample:

## a-with-grave

* Base Letter: a
* Appearance: à
* Name (de): Kleines a betont mit Gravis
* Name (en): Lowercase e stressed with grave
* Sample: [![a-with-grave](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/a-with-grave.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (win): `[shift]`+`[acute]`-`a`
* Transliteration: 00E0

## c-with-cedilla

* Base Letter: c
* Appearance: ç
* Name (de): Kleines a betont mit Cedille
* Name (en): Lowercase e stressed with cedilla
* Sample: [![c-with-cedilla](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/c-with-cedilla.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (win): `[alt gr]`+`[acute]`-`c`
* Transliteration: 00E7

## e-with-diaeresis

* Base Letter: e
* Appearance: ë	
* Name (de): Kleines e betont mit Trema/Umlaut
* Name (en): Lowercase e stressed with diaeresis
* Sample: [![e-with-diaeresis](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/e-with-diaeresis.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Transliteration: 00EB

## u-with-circumflex

* Base Letter: u
* Appearance: û
* Name (de): Kleines u betont mit Circumflex
* Name (en): Lowercase u stressed with circumflex
* Sample: [![u-with-circumflex](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/u-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Shortcut (win): `^`-`u`
* Transliteration: 00FB

## e-with-grave

* Base Letter: e
* Appearance: è
* Name (de): Kleines e betont mit Gravis
* Name (en): Lowercase u stressed with grave
* Sample: [![e-with-grave](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/e-with-grave.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Shortcut (win): `[shift]`+`[acute]`-`e`
* Transliteration: 00E8

## ligature-ct

* Base Letter: c; t
* Name (de): ct-Ligatur
* Name (en): ct-ligature
* Sample: [![ligature-ct](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/ligature-ct.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Notes (de): Konsonantische Ligaturen werden grundsätzlich gespalten
* Notes (en): Consonantal ligatures are principally to be split

## a-with-circumflex

* Base Letter: a
* Appearance: â
* Name (de): Kleines a betont mit Circumflex
* Name (en): Lowercase a stressed with circumflex
* Sample: [![a-with-circumflex](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/a-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/78/?cHash=40d55215d5107cab56fbd33245164847)
* Shortcut (win): `^`-`a`
* Transliteration: 00E2

## u-with-diaeresis

* Base Letter: u
* Appearance: ü
* Name (de): Kleines u betont mit Trema/Umlaut
* Name (en): Lowercase u stressed with diaeresis
* Sample: ![u-with-diaeresis](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/u-with-diaeresis.png)
* Transliteration: 00FC

## i-with-diaeresis

* Base Letter: i
* Appearance: ï
* Name (de): Kleines i betont mit Trema/Umlaut
* Name (en): Lowercase i stressed with diaeresis
* Sample: [![i-with-diaeresis](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/i-with-diaeresis.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/206/?cHash=0417755c966804a219f6e1ff433ed811)
* Transliteration: 00EF

## o-with-circumflex

* Base Letter: o
* Appearance: ô
* Name (de): Kleines o betont mit Circumflex
* Name (en): Lowercase i stressed with circumflex
* Sample: [![o-with-circumflex](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/o-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/206/?cHash=0417755c966804a219f6e1ff433ed811)
* Transliteration: 00F4

## capital-ligature-ae

* Base Letter: A, E
* Appearance: Æ
* Name (de): Große AE-Ligatur
* Name (en): Uppercae AE-ligature
* Sample: [![capital-ligature-ae](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/capital-ligature-ae.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1286/624/?cHash=f1b2b162b8c7fe2d4fe9b1a7981a4643)
* Transliteration: 00C6

## ligature-st

* Base Letter: s, t 
* Name (de): st-ligatur mit scharfem S
* Name (en): st-ligature with sharp s
* Sample: [![ligature-st](https://github.com/UB-Mannheim/ubma-screenshots/blob/ocr-characters/ocr-characters/ligature-st.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1306/232/?cHash=fb383eb6b3bf8833a316c10204434a86)



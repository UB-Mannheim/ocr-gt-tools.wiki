# Table of special characters with samples

**Developers** Install [this user script](https://greasyfork.org/en/scripts/18942-extract-special-characters) in Tampermonkey (Chromium) or Greasemonkey (Firefox) to validate, test and export the data on this page. Install the script then return to this page. It will add a toolbar at the bottom.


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

* **`Recognition`**: This is the Unicode letter (or combination of letters) which should be recognized and entered for this special character.
* **`Sample`**: One or more sample images, consisting of an `<a>` that links to the *landing page* that contains this sample and inside the link, an `<img>` with the actual letter. You can use [Markdown for this, if you wish](http://meta.stackexchange.com/a/38917/316303).
* **`Base Letter`**: A List of related letters, which can be easily entered (i.e. mainly ASCII letters) and which can be used for searching or sorting for the correct recognition. Related letters can be for example the unaccented version of the special character or some otherwise similar letter.
* **`Name (en|de)`**: Human readable name of the letter, qualified by language (for display)
* `Shortcut (Windows)`: Keyboard shortcut to produce the letter in Windows
* `Shortcut (Linux)`: Keyboard shortcut to produce the letter in Linux
* `Related`: Links to related entries in this page.
* `Notes (en|de)`: Notes, can include links

<!-- begin data -->

## a-with-circumflex

* Recognition: â
* Base Letter: a
* Name (de): Kleines a betont mit Circumflex
* Name (en): Lowercase a stressed with circumflex
* Sample: [![a-with-circumflex](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/a-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/78/?cHash=40d55215d5107cab56fbd33245164847)
* Shortcut (Windows): <kbd>^</kbd><kbd>a</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>2</kbd><kbd>6</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>2</kbd>

## a-with-grave

* Recognition: à
* Base Letter: a
* Name (de): Kleines a betont mit Gravis
* Name (en): Lowercase e stressed with grave
* Sample: [![a-with-grave](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/a-with-grave.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (Windows): <kbd>shift+´</kbd><kbd>a</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>2</kbd><kbd>4</kbd>
* Shortcut (Linux):  <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>0</kbd>


## c-with-cedilla

* Recognition: ç
* Base Letter: c
* Name (de): Kleines a betont mit Cedille
* Name (en): Lowercase e stressed with cedilla
* Sample: [![c-with-cedilla](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/c-with-cedilla.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (Windows): <kbd>Alt Gr+´</kbd><kbd>c</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>1</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>7</kbd>

## e-with-acute

* Recognition: é
* Base Letter: e
* Name (de): Kleines e betont mit Akut
* Name (en): Lowercase e stressed with acute
* Sample: [![e-with-acute](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-acute.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (Windows): <kbd>´</kbd><kbd>e</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>3</kbd>
* Shortcut (Linux):  <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>9</kbd>

## e-with-circumflex

* Recognition: ê
* Base Letter: e
* Name (de): Kleines e betont mit Circumflex
* Name (en): Lowercase e stressed with circumflex
* Sample: [![e-with-circumflex](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/12/?cHash=9f62350f51944ebbfc4498e6f8736d72)
* Shortcut (Windows): <kbd>^</kbd><kbd>e</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>4</kbd>
* Shortcut (Linux): <kbd>^</kbd><kbd>e</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>a</kbd>

## e-with-diaeresis

* Recognition: ë
* Base Letter: e
* Name (de): Kleines e betont mit Trema/Umlaut
* Name (en): Lowercase e stressed with diaeresis
* Sample: [![e-with-diaeresis](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-diaeresis.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>5</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>b</kbd>

## e-with-grave

* Recognition: è
* Base Letter: e
* Name (de): Kleines e betont mit Gravis
* Name (en): Lowercase e stressed with grave
* Sample: [![e-with-grave](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-grave.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4); [![e-with-grave-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-grave-2.jpg)](http://digi.bib.uni-mannheim.de/fileadmin/digi/417576986/max/417576986_0012.jpg)
* Shortcut (Windows): <kbd>Shift+´</kbd><kbd>e</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>2</kbd>
* Shortcut (Linux): <kbd>Shift+´</kbd><kbd>e</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>e</kbd><kbd>8</kbd>

## e-with-macron

* Recognition: ē
* Base Letter: e
* Name (de): Kleines e betont mit Makron
* Name (en): Lowercase e stressed with macron
* Sample: [![e-with-macron](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/e-with-macron.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/11/)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>7</kbd><kbd>5</kbd> 
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>1</kbd><kbd>3</kbd>

## o-with-macron

* Recognition: ō
* Base Letter: o
* Name (de): Kleines o betont mit Makron
* Name (en): Lowercase o stressed with macron
* Sample: [![o-with-macron](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/o-with-macron.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/11/); [![o-with-macron-2](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/o-with-macron-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/16/)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>3</kbd><kbd>3</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>D</kbd><kbd>4</kbd>

## u-with-macron

* Recognition: ū
* Base Letter: u
* Name (de): Kleines u betont mit Makron
* Name (en): Lowercase u stressed with macron
* Sample: [![u-with-macron-2](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/u-with-macron-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/16/);[![u-with-macron](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/u-with-macron.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/11/)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>6</kbd><kbd>3</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>6</kbd><kbd>B</kbd>

## i-with-diaeresis

* Recognition: ï
* Base Letter: i
* Name (de): Kleines i betont mit Trema/Umlaut
* Name (en): Lowercase i stressed with diaeresis
* Sample: [![i-with-diaeresis](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/i-with-diaeresis.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/206/?cHash=0417755c966804a219f6e1ff433ed811)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>9</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>E</kbd><kbd>F</kbd>

## o-with-circumflex

* Recognition: ô
* Base Letter: o
* Name (de): Kleines o betont mit Circumflex
* Name (en): Lowercase i stressed with circumflex
* Sample: [![o-with-circumflex](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/o-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/206/?cHash=0417755c966804a219f6e1ff433ed811)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>4</kbd><kbd>4</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>F</kbd><kbd>4</kbd>

## u-with-circumflex

* Recognition: û
* Base Letter: u
* Name (de): Kleines u betont mit Circumflex
* Name (en): Lowercase u stressed with circumflex
* Sample: [![u-with-circumflex](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/u-with-circumflex.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4)
* Shortcut (Windows): <kbd>^</kbd><kbd>u</kbd>; <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>5</kbd><kbd>1</kbd>
* Shortcut (Windows): <kbd>^</kbd><kbd>u</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>F</kbd><kbd>B</kbd>


<!--
## u-with-diaeresis

* Recognition: ü
* Base Letter: u
* Name (de): Kleines u betont mit Trema/Umlaut
* Name (en): Lowercase u stressed with diaeresis
* Sample: ![u-with-diaeresis](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/u-with-diaeresis.png)
-->

## ligature-ct

* Recognition: ct
* Base Letter: ct; c; t
* Name (de): ct-Ligatur
* Name (en): ct ligature
* Sample: [![ligature-ct](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ct.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1177/15/?cHash=30149126ee3a713675f604b9d1db6ba4);[![ligature-ct-3](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ct-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/294/?cHash=4e4a311d6ad8460a8e10ad98a81a9a2f)
* Notes (de): Konsonantische Ligaturen werden grundsätzlich gespalten
* Notes (en): Consonantal ligatures are principally to be split

## capital-ligature-ae

* Recognition: Æ
* Base Letter: AE; A; E
* Name (de): Große AE-Ligatur
* Name (en): Uppercase AE ligature
* Sample: [![capital-ligature-ae](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/capital-ligature-ae.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1286/624/?cHash=f1b2b162b8c7fe2d4fe9b1a7981a4643)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>9</kbd><kbd>8</kbd>
* Shortcut (Linux): <kbd>Alt Gr</kbd>+<kbd>Shift</kbd><kbd>a</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>C</kbd><kbd>6</kbd>

## ligature-st

* Recognition: st
* Base Letter: st; s; t
* Name (de): st-ligatur mit scharfem S
* Name (en): st ligature with sharp s
* Sample: [![ligature-st](https://raw.githubusercontent.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-st.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1306/232/?cHash=fb383eb6b3bf8833a316c10204434a86)

## ligature-ff

* Recognition: ff
* Base Letter: ff; f; ﬀ
* Name (de): ff-Ligatur
* Name (en): ff-ligatur
* Sample: [![ligature-ff](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligatur-ff.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/434664219/max/434664219_0042.jpg)

## ligatur-ss

* Recognition: ss
* Base Letter: ss; ff; s; ſſ
* Name (de): ss-Ligatur mit langem s
* Name (en): ss ligature with sharp s
* Sample: [![ligatur-ss](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligatur-ss.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/434664219/max/434664219_0042.jpg)

## ligatur-fi

* Recognition: fi
* Base Letter: fi; ﬁ
* Name (de): fi-Ligatur
* Name (en): fi ligature
* Sample: [![ligatur-fi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligatur-fi.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/425459462/max/425459462_0882.jpg)

## ligature-fl

* Recognition: fl
* Base Letter: fl; ﬂ
* Name (de): fl-Ligatur
* Name (en): fl ligature
* Sample: [![ligature-fl](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-fl.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/425459462/max/425459462_0882.jpg)

## ligatur-si

* Recognition: si
* Base Letter: si; ſi
* Name (de): si-Ligatur mit langem s
* Name (en): si ligature with sharp s
* Sample: [![ligatur-si](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligatur-si.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/434664219/max/434664219_0042.jpg)

## ligatur-ssi

* Recognition: ssi
* Base Letter: ssi; ſſi
* Name (de): ssi-Ligatur mit langem s
* Name (en): ssi ligature with sharp s
* Sample: [![ligatur-ssi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligatur-ssi.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/434664219/max/434664219_0042.jpg)

## superscripted-9

* Recognition: ꝰ
* Base Letter: 9; '
* Name (de): Hochgestellte 9 als Vorläufer des Apostrophs
* Name (en): Superscripted 9 as precedant of the apostrophe
* Sample: [![superscripted-9](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/superscripted-9.png)](http://digi.bib.uni-mannheim.de/fileadmin/digi/445481072/max/445481072_0024.jpg)
* Notes (de): Steht für `os`, `us`, `is` oder `s` (Genitiv, Wortendung), vgl. https://en.wikipedia.org/wiki/Scribal_abbreviation#Marks_with_independent_meaning

## ligature-et
* Recognition: &
* Base Letter: e; t; &
* Name (de): Alte lateinische et-Ligatur oder Kaufmanns-Und
* Name (en): Old latin et ligature or ampersand
* Sample: [![et-sign](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/et-sign.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1286/152/?cHash=2f0d3f5bc71aaf06437af38409e80d4d); [![et-sign-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/et-sign-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1323/128/?cHash=7c23ded2575dbba798aac603336aa5fc);[![et](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/et.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1303/66/?cHash=1075957cbe060e0ce750939e7700b7eb);[![ampersand](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ampersand.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1286/152/?cHash=2f0d3f5bc71aaf06437af38409e80d4d)

## ligature-ae
* Recognition: æ
* Base Letter: a; e; ae
* Name (de): Kleine ae-Ligatur
* Name (en): Lowercase ae ligature
* Sample: [![ligature-ae](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ae.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1830/62/?cHash=81766a0e68169fc319c9604ff782f57c); [![ligature-ae-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ae-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1323/71/?cHash=03cf1f2adb4cf1a37e9a86f9f24547bf); [![ligature-ae-3](https://rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ae-3.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1290/24/?cHash=c74ceb872ebb117e5b802cb252b94c73)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>2</kbd><kbd>3</kbd><kbd>0</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>0</kbd><kbd>E</kbd><kbd>6</kbd>

## ligature-oe
* Recognition: œ
* Base Letter: o; e; oe
* Name (de): Kleine oe-Ligatur
* Name (en): Lowercase oe ligature
* Sample: [![ligature-oe](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-oe.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1290/658/?cHash=5c425b86dd4c7f8d3dd3530ed9e417c4); [![ligature-oe-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-oe-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1323/76/?cHash=6b64adf203a7f3962d23e246f54fa8cc)
* Shortcut (Windows): <kbd>Alt</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>5</kbd><kbd>6</kbd>
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>1</kbd><kbd>5</kbd><kbd>3</kbd>

## ligature-ij
* Recognition: ij
* Base Letter: i; j; ij
* Name (de): Kleine ij-Ligatur
* Name (en): Lowercase ij ligature
* Sample: [![ligature-ij](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-ij.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1323/71/?cHash=03cf1f2adb4cf1a37e9a86f9f24547bf)

## ligature-que
* Recognition: que
* Base Letter: q; u; e; que; B
* Name (de): Lateinische "-que"-Ligatur
* Name (en): Latin "-que" ligature
* Sample: [![ligature-que](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-que.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1323/128/?cHash=7c23ded2575dbba798aac603336aa5fc);[![ligature-que-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/ligature-que-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1830/83/?cHash=23aaee411780453f9fae8b8b75796a9e)

## section-mark
* Recognition: §
* Base Letter: §; S; s
* Name (de): Paragraphenzeichen
* Name (en): Section mark
* Sample: [![section-mark](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/section-mark.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1830/122/?cHash=6229215088a8797b004cf1c1a4e4c598);[![section-mark-2](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/section-mark-2.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/294/?cHash=4e4a311d6ad8460a8e10ad98a81a9a2f)

## greek-zeta
* Recognition: ζ
* Base Letter: z
* Name (de): Kleines griechisches zeta
* Name (en): Lowercase greek zeta
* Sample: [![greek-lowercase-zeta](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-zeta.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/294/?cHash=4e4a311d6ad8460a8e10ad98a81a9a2f)
* Shortcut (Windows):  <kbd>Alt</kbd>+<kbd>0</kbd><kbd>9</kbd><kbd>5</kbd><kbd>0</kbd> 
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>6</kbd>


## cross
* Recognition: †
* Base Letter: +; t
* Name (de): Kreuz
* Name (en): Cross
* Sample: [![cross](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/cross.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1625/155/?cHash=71168bd6d90662144c9be60d07da419f)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>2</kbd><kbd>0</kbd><kbd>2</kbd><kbd>0</kbd>

## greek-gamma
* Recognition: γ
* Base Letter: g
* Name (de): Kleines griechisches Gamma
* Name (en): Lowercase greek gamma
* Sample: [![greek-lowercase-gamma](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-gamma.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/335/?cHash=2bb96a8683652ce8137cb77fc37f2b89)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>3</kbd>

## greek-chi
* Recognition: χ
* Base Letter: c; h
* Name (de): Kleines griechisches Chi
* Name (en): Lowercase greek Chi
* Sample: [![greek-lowercase-chi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-chi.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/340/?cHash=059407fe3144240b064a5624a7f821f2)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>7</kbd>

## greek-psi
* Recognition: ψ
* Base Letter: p; s 
* Name (de): Kleines griechisches Psi
* Name (en): Lowercase greek Psi
* Sample: [![greek-lowercase-psi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-psi.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/340/?cHash=059407fe3144240b064a5624a7f821f2)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>8</kbd>

## greek-omega
* Recognition: ω
* Base Letter: o 
* Name (de): Kleines griechisches Omega
* Name (en): Lowercase greek Omega
* Sample: [![greek-lowercase-omega](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-omega.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/340/?cHash=059407fe3144240b064a5624a7f821f2)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>9</kbd>

## greek-alpha
* Recognition: α
* Base Letter: a
* Name (de): Kleines griechisches Alpha
* Name (en): Lowercase greek Alphqa
* Sample: [![greek-lowercase-alpha](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-alpha.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/340/?cHash=059407fe3144240b064a5624a7f821f2)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>1</kbd>

## greek-beta
* Recognition: β
* Base Letter: a
* Name (de): Kleines griechisches Beta
* Name (en): Lowercase greek Beta
* Sample: [![greek-lowercase-beta](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-beta.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/340/?cHash=059407fe3144240b064a5624a7f821f2)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>2</kbd>

## greek-pi
* Recognition: π
* Base Letter: p
* Name (de): Kleines griechisches Pi
* Name (en): Lowercase greek Pi
* Sample: [![greek-lowercase-pi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-pi.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/351/?cHash=2165baac11435a1fdb9a77c88155cd21)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>0</kbd>

## greek-rho
* Recognition: ρ
* Base Letter: r
* Name (de): Kleines griechisches Rho
* Name (en): Lowercase greek Rho
* Sample: [![greek-lowercase-rho](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-rho.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/351/?cHash=2165baac11435a1fdb9a77c88155cd21)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>1</kbd>

## greek-omikron
* Recognition: ο
* Base Letter: o
* Name (de): Kleines griechisches Omikron
* Name (en): Lowercase greek Omikron
* Sample: [![greek-lowercase-omikron](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-omikron.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/351/?cHash=2165baac11435a1fdb9a77c88155cd21)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>F</kbd>

## greek-my
* Recognition: μ
* Base Letter: m
* Name (de): Kleines griechisches My
* Name (en): Lowercase greek My
* Sample: [![greek-lowercase-my](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-my.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/360/?cHash=06af3a1cdd48066303ebaa85735aad6c)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>C</kbd>

## greek-ny
* Recognition: ν
* Base Letter: n
* Name (de): Kleines griechisches Ny
* Name (en): Lowercase greek Ny
* Sample: [![greek-lowercase-ny](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-ny.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/360/?cHash=06af3a1cdd48066303ebaa85735aad6c)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>D</kbd>

## greek-xi
* Recognition: ξ
* Base Letter: x
* Name (de): Kleines griechisches Xi
* Name (en): Lowercase greek Xi
* Sample: [![greek-lowercase-xi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-xi.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/360/?cHash=06af3a1cdd48066303ebaa85735aad6c)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>E</kbd>

## greek-eta
* Recognition: η
* Base Letter: e
* Name (de): Kleines griechisches Eta
* Name (en): Lowercase greek Eta
* Sample: [![greek-lowercase-eta](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-eta.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/683/?cHash=abd95e6293985af4991be974424638bd)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>7</kbd>

## greek-theta
* Recognition: ϑ
* Base Letter: t; h
* Name (de): Kleines griechisches Theta
* Name (en): Lowercase greek Theta
* Sample: [![greek-lowercase-theta](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-theta.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/683/?cHash=abd95e6293985af4991be974424638bd)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>8</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>D</kbd><kbd>1</kbd>

## greek-iota
* Recognition: ι
* Base Letter: i
* Name (de): Kleines griechisches Iota
* Name (en): Lowercase greek Iota
* Sample: [![greek-lowercase-iota](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-iota.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/683/?cHash=abd95e6293985af4991be974424638bd)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>9</kbd>

## greek-kappa
* Recognition: ϰ
* Base Letter: k
* Name (de): Kleines griechisches Kappa
* Name (en): Lowercase greek Kappa
* Sample: [![greek-lowercase-kappa](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-kappa.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/683/?cHash=abd95e6293985af4991be974424638bd)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>A</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>F</kbd><kbd>0</kbd>

## greek-lambda
* Recognition: λ
* Base Letter: l
* Name (de): Kleines griechisches Lambda
* Name (en): Lowercase greek Lambda
* Sample: [![greek-lowercase-lambda](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-lambda.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/683/?cHash=abd95e6293985af4991be974424638bd)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>B</kbd><kbd>B</kbd>

## greek-sigma
* Recognition: σ
* Base Letter: s; z
* Name (de): Kleines griechisches Sigma
* Name (en): Lowercase greek Sigma
* Sample: [![greek-lowercase-sigma](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-sigma.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/729/?cHash=61d627d0a0b76a635a2c795f04f20f0f)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>3</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>2</kbd>

## greek-tau
* Recognition: τ
* Base Letter: t
* Name (de): Kleines griechisches Tau
* Name (en): Lowercase greek Tau
* Sample: [![greek-lowercase-tau](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-tau.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/729/?cHash=61d627d0a0b76a635a2c795f04f20f0f)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>4</kbd>

## greek-ypsilon
* Recognition: υ
* Base Letter: i; u; v; f
* Name (de): Kleines griechisches Ypsilon
* Name (en): Lowercase greek Ypsilon
* Sample: [![greek-lowercase-ypsilon](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-ypsilon.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/729/?cHash=61d627d0a0b76a635a2c795f04f20f0f)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>5</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>D</kbd><kbd>2</kbd>

## greek-phi
* Recognition: φ
* Base Letter: p; h; f
* Name (de): Kleines griechisches Phi
* Name (en): Lowercase greek Phi
* Sample: [![greek-lowercase-phi](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/greek-lowercase-phi.png)](http://digi.bib.uni-mannheim.de/seitenansicht_suche/dlf/1293/729/?cHash=61d627d0a0b76a635a2c795f04f20f0f)
* Shortcut (Linux): <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>C</kbd><kbd>6</kbd>; <kbd>Strg</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>+<kbd>0</kbd><kbd>3</kbd><kbd>D</kbd><kbd>5</kbd>

### Currency

## pfennig
* Recognition: ₰
* Base Letter: pf
* Name (de): Pfennig
* Name (en): penny
* Sample: [![pfennig](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/pfennig.png)](http://digi.bib.uni-mannheim.de/af_seitenansicht_sammlung/?id=44&tx_dlf%5Bid%5D=2905&tx_dlf%5Bpage%5D=351)
## mark
* Recognition: ℳ
* Base Letter: M
* Name (de): Mark
* Name (en): mark
* Sample: [![mark](https://cdn.rawgit.com/UB-Mannheim/ubma-screenshots/master/ocr-characters/mark.png)](http://digi.bib.uni-mannheim.de/af_seitenansicht_sammlung/?id=44&tx_dlf%5Bid%5D=2906&tx_dlf%5Bpage%5D=70)

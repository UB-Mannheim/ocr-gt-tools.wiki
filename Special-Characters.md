# Table of special characters with samples

Start every letter with a second-level heading (`##`)

Use a unique, short description of the letter as the heading. Use only lowercase letters and hyphens, no spaces (this makes it easy to link.

In the section use one bulleted `* ` list.

Every list item contains of a variable name and one or more values, separated by colon `:`.

Multiple values are separated by semicolon `;`).

All variable names that have free text values must be suffixed with the 2-letter language code in brackets, e.g. ` (en)`.

Upload all samples to the [`ocr-characters` folder of the ubma-screenshots project](https://github.com/UB-Mannheim/ubma-screenshots) and link them from there.

```
      Language
        /\
* Name (de): ae Ligatur
* Base Letter: a; e; ae
  \_______/    \  |  /
  Variable     Values
```

Available Variables (**Required**):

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
* Related: LATIN SMALL LETTER E WITH MACRON
* Name (de): Kleines e betont mit Tilde
* Name (en): Lowercase e stressed with tilde
* Notes (de): Vermutlich dasselbe wie [#e-with-macron](#e-with-macron)
* Sample: [![Foo](https://github.com/UB-Mannheim/ubma-screenshots/raw/ocr-characters/ocr-characters/e-stressed-tilde.png)](http://digi.bib.uni-mannheim.de/seitenansicht_sammlung//dlf/1327/11/)
* Shortcut
* 
* 
* 

## e-with-macron

* Base Letter: e
* Related: LATIN SMALL LETTER E WITH MACRON
* Name (de)
* Name (en)
* Notes (de9
*
<!-- TODO -->
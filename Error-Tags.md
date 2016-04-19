# Table of special Occurrences in hOCR-Files

Start every special occurrence with a second-level heading (`##`)

Use a unique, short description of the occurrence as the heading. use lowercase letters and hyphens, no spaces (this makes it easy to link).

In the section use one bulleted `*` list.

Every list item contains of a variable name (label) and one or more values, separated by colon `:`.

Multiple values are separated by semicolon `;`.

## wrong-image-section
* name (en): Incorrectly captured image section which contains no straight line of text but empty spaces or page margins etc. 
* name (de): Falsch erfasste Bildausschnitte, die keine Textzeile enthalten, sondern leere Seitenbereiche oder Seitenränder usw.
* total: 443
* frequency avg: 5,7
* example: 

## text-blocked
* name (en): Blocked text with visible blanks between the letters
* name (de): Gesperrter Text mit sichtbaren Leerzeichen zwischen den Buchstaben
* total: 51
* frequency avg: 0,7
* example:

## text-italic
* name (en): Line completely or in parts in italics
* name (de): Zeile vollständig oder teilweise in kursiver Schrift
* total: 156
* frequency avg: 2,0
* example:

## initial
* name (en): initial character
* name (de): Initiale
* comment: This most likely causes [wrong-image-section](## wrong-image-section)
* total: 10
* frequency avg: 0,1
* example: 

## 
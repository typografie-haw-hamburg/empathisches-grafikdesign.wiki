Auf dieser Seite können Verbesserungsvorschläge oder Ideen für neue Funktionen in basil.js gesammelt werden.

* mit basil Musterseiten zuweisen
* Anordnung von Elementen ändern (in den Hintergrund schieben etc.)
* Farben per Hex-Wert angeben
* Bei der Verwendung von "b.canvasMode(b.MARGIN);" wird "b.bounds();" falsch berechnet und ist um den Wert der Margins verschoben.
* Funktion, um Textrahmen an Textgröße anzupassen
* b.contains() - Herausfinden, ob ein Wortteil in einem Text enthalten ist.
* b.width und b.height werden bei erstmaligem ausführen des Scripts falsch berechnet, wenn die Dokumentgröße mit `doc.documentPreferences.properties = { pageHeight: 250, pageWidth: 176};` verändert wurde. [Beispielscript](https://github.com/jensschnitzler/InDesign-Scripts/blob/master/BWidth-BHeight-Error.jsx), [Bild: 1. Ausführung](https://github.com/jensschnitzler/InDesign-Scripts/blob/master/BWidth-BHeight-Error-1.png), [Bild: 2. Ausführung](https://github.com/jensschnitzler/InDesign-Scripts/blob/master/BWidth-BHeight-Error-2.png)
* Beispielskripts für die Befehle auf http://basiljs.ch/reference/
* b.download auch für Windows kompatibel machen
* Mehrere Parameter bei b.endswith zulassen: `b.endswith ( x, [".jpg", ".png"] );`
* `b.layer()` -> zusätzlicher Parameter, um die z-Position einer Ebene festzulegen
* Mit basil ein Script in einem anderen ausführen
* `b.linkTextFrames()` soll mehrere Textrahmen als Input annehmen können oder einen Array mit Textrahmen.

## Abgehakte Wünsche ✅
* Rechtecke sollen auch mit abgerundeten Ecken gezeichnet werden können

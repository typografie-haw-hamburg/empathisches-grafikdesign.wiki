# if / else
Die if-Anweisung ist eine sogenannte *konditionale Anweisung* (engl. conditional statement), das heißt, der in ihr enthaltene Programmcode wird nur ausgeführt, wenn eine bestimmte Voraussetzung erfüllt ist. Das if-Statement lässt sich somit dazu nutzen, den eigentlichen Programmablauf zu ändern und somit "Abzweigungen" in das Programm einzubauen.

Grundstruktur des if-Statements:
```js
if( x === 4 ) {
  // do something
}
```

In den Klammern wird die Voraussetzung überprüft. Im obigen Beispiel wird überprüft, ob die Variable `x` momentan dem Wert 4 entspricht. Ist das der Fall, wird der Programmcode in den geschweiften Klammern ausgeführt. Ist es hingegen *nicht* der Fall, wird der Code in den geschweiften Klammern übersprungen. So kann der Ablauf des Programmes unterschiedlich sein, je nachdem welcher Wert in der Variablen `x` gespeichert ist.

Zusätzlich kann das if-Statement zusammen mit einem else-Statement benutzt werden. Die Struktur dieser Statements sieht dann wie folgt aus:

```js
if( x === 4 ) {
  // do something
} else {
  // do something else
}
```

Wird ein else-Statement verwendet, dann wird der Programmcode in den geschweiften Klammern (hinter dem else-Statement) immer dann ausgeführt, wenn die Bedingung des if-Statements *nicht* zutrifft. Ist im obigen Beispiel `x` also 4, wird der Programmcode beim if-Statement ausgeführt. Ist er hingegen *nicht* 4, dann wird der Code im else-Statement ausgeführt.
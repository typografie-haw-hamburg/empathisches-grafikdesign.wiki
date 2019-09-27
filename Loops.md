# for-loop
Mit einem for-loop kann man Befehle loopen, d.h. sie mehrmals ausführen.

Grundstruktur des for-loops:
```js
for(var i = 0; i < 42; i++) {
  // do something
}
```

In den runden Klammern wird die Zählvariable `i` festgelegt und wie lange der loop läuft.

* `var i = 0` Die Zählvariable wird auf den Wert 0 gesetzt.
* `i < 42` Der loop läuft, so lange `i` kleiner als 42 ist, also genau 42 mal (beim ersten Durchlauf hat `i` den Wert 0).
* `i++` `i` wird mit jedem Schleifendurchlauf um 1 erhöht.

In den geschweiften Klammern stehen die Befehle, die mehrfach wiederholt werden sollen. Dabei kann man die Variable `i` nutzen, z.B.:

```js
for(var i = 0; i < 42; i++) {
  print("Der Loop wird zum " + (i + 1) + ". mal durchlaufen.");
}
```
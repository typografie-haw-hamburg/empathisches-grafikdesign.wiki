Eine neue Variable legt ihr folgendermaßen fest:

Grundstruktur des for-loops:
```js
var myNumber = 42;
```

Das reservierte Wort `var` zeigt an, dass eine Variable festgelegt wird. Das folgende Wort ist der Name der Variablen. Er darf Buchstaben, Unterstrich und Bindestrich, sowie Zahlen (diese allerdings nicht am Anfang des Namens) enthalten. Variablen die aus zwei Wortbestandteilen bestehen schreibt man im [camelCase](https://de.wikipedia.org/wiki/Binnenmajuskel#Programmiersprachen).

Das `=` ist der Zuweisungsoperator. Der Wert hinter diesem Operator wird der neuen Variablen *zugewiesen*.

Variablen können immer wieder geändert werden, indem mit dem Zuweisungsoperator ein neuer Wert zugewiesen wird:

```js
var myNumber = 42;
myNumber = 23;

b.println(myNumber) // --> 23
```

Beim erneuten Zuweisen sollte man das Stichwort `var` nicht nochmal nutzen, da die Variable bereits existiert.

Man kann auch mit einem mathematischen Operator zusammen die Variable nutzen, um sich selbst zu überschreiben:

```js
var myNumber = 42;
myNumber = myNumber + 23;

b.println(myNumber) // --> 65
```
# Sprachänderungen
* JDK 25: 
  * Flexible Constructor Bodies
* JDK 24: Keine finalen Sprachänderungen 
* JDK 23: Keine finalen Sprachänderungen 
* JDK 22: 
  * Unnamed Variables & Patterns

# Flexible Constructor Bodies

[JEP 513](https://openjdk.org/jeps/513)

## Zusammenfassung
* Im Rumpf eines Konstruktors dürfen Anweisungen vor einem expliziten Konstruktoraufruf, d. h. super(...) oder this(...), erscheinen. Solche Anweisungen dürfen sich nicht auf das in Erzeugung befindliche Objekt beziehen, können jedoch dessen Felder initialisieren und andere sichere Berechnungen durchführen.
* Auf diese Weise können z.B. Argumente validiert werden, bevor der Konstruktor der Basisklasse aufgerufen wird.

# Unnamed Variables & Patterns 

[JEP 456](https://openjdk.org/jeps/456)

## Zusammenfassung
* Die Sprache Java wird um namenlose Variablen und Muster erweitert. Diese können verwendet werden, wenn die Syntax eine Variablendeklaration bzw. ein eingebettetes Muster fordert, obwohl die Variable oder das Muster im Code nicht benutzt werden.
* Namenlose Variablen und Muster werden als Unterstrich notiert.


# Pattern Matching for switch

[JEP 441](https://openjdk.org/jeps/441)
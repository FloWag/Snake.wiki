# Schlange

Die Schlange (bzw. Snake) ist ähnlich wie die Datenstruktur **Queue** implementiert. 
Hierbei sind die **SnakePart**s die einzelnen **Nodes**.

![](http://i.imgur.com/PR3oJJL.png)

Einziger Unterschied zur Queue-Struktur ist die "doppelte Referenz-Richtung":
- nextPart
- previousPart

Die "doppelte Referenz-Richtung" ist hierbei gewählt worden, weil bei der **move()** Methode auch einmal in inverser Reihenfolge durch die Snake-Parts iteriert werden muss. 

Ansonsten sollte das Diagramm trivial sein.
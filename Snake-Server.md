![](http://i.imgur.com/i4WdvWM.png)

[SnakeServer.java](https://github.com/FloWag/Snake/blob/master/src/main/java/org/florian_wagner/snake/game/SnakeServer.java) erbt die Methoden von der **Server**-Klasse.
Auch der **SnakeServer** besitzt einen **Thread**, der dauerhaft die **update()** Methode auführt.
Die **update()** Methode bearbeitet Tick für Tick den Spielprozess.
Eine **render()** Methode gibt es bei dem **SnakeServer** nicht, da der Server unabhängig von jeglicher Visualisierung ist.
Stattdessen werden die Daten zur Berechnung der Visualisierung mit den Methoden **updateScoreboard()** und **updateMatchfield()** zu Strings serialisiert und zu allen Clients gesendet.

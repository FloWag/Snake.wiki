Das Herz des Offline-Spielmodus' ist die Klasse [OfflineGame.java](https://github.com/FloWag/Snake/blob/master/src/main/java/org/florian_wagner/snake/game/OfflineGame.java)

![](http://i.imgur.com/xIrHHor.png)

Die Methode **init()** wird direkt beim Start eines neuen Offline-Games ausgeführt.
Hierbei werden Attribute initialisiert sowie Gui und Game-Thread gestartet.

Die Methoden **update()** und **render()** werden automatisch bei jedem Game-Tick vom Game-Thread ausgeführt.
Dabei sorgt die **update()** Methode für die Bewegung der Snake sowie für andere spielabhängige Ereignisse.
Die **render()** Methode malt den aktuellen Spielfortschritt auf die GUI.

Der Rest der Klasse ist trivial und selbsterklärend.
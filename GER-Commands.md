# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Seitenzahlen fangen immer bei 0 an.

# Befehle
|Benutzung|Beschreibung|
|---------|---------|
|/vss|InfoBefehl für alle Befehle des SaLE Plugins, welche man selbst die Permission für hat.|
|/vss storage|Zwischenbefehl|
|/vss storage breaktoggle|Toggelt, dass man direkt Lagerschilder abschlagen kann, egal wem Sie gehören. Diese Lager werden sofort gelöscht.|
|/vss storage toggle|Toggelt, dass man fremde Lager dessen Einstellungen bedienen kann.|
|/vss storage delete &lt;xxx:yyy...&gt;|Löscht alle Lager, welche auf die angegeben Parameter hören. Parameter sind kombinierbar. Parameter sind: id:Zahl, player:Spielername, server:Servername, world: Weltenname, radius: Zahl (Setzt gleichzeitig auch den Server und die Welt) und item:item (Nimmt das Item, welches sich in der Haupthand befindet).|
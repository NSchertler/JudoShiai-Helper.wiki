![Screenshot](img/home.jpg)

Der JudoShiai-Helper kann Wiegelisten auf Basis der im Turnier gespeicherten Kämpfer erstellen.
Die Wiegelisten werden dabei als PDF-Datei erzeugt und bestehen aus einer Übersichtsliste und den eigentlichen Wiegelisten.
Für beide Teile kann im Einstellungsbereich ausgewählt werden, welche Papierformate verwendet werden sollen.
Bei wenigen Kämpfern pro Wiegeliste kann bspw. das A5-Format ausgewählt werden, sodass zwei Seiten pro Blatt gedruckt werden können.

Aktuell werden die Kämpfer ausschließlich nach Verein und Altersklasse gruppiert und so auf einzelne Wiegelisten verteilt.
Weitere Optionen können bei Bedarf ergänzt werden (auf Anfrage oder direkt per Pull Request).

Alters- und Gewichtsklassen werden dabei aus der für jeden Kämpfer hinterlegten "gemeldeten Klasse" in Shiai extrahiert. Die gemeldete Klasse muss dabei die Form `[AK][GK]` haben, wobei die Gewichtsklasse `[GK]` mit `+` oder `-` beginnen muss. Beide Teile der Klasse sind dabei optional. Gültige Beispiele für gemeldete Klassen sind: `U15m-40`, `U18w` oder `+100`. Ab Version 1.2 des JudoShiai-Helpers kann auf den Wiegelisten auch das exakte Gewicht der Kämpfer anstelle der registrierten Gewichtsklasse eingetragen werden.

Sind Coach-Ids für die Kämpfer im Turnier hinterlegt, werden diese ebenfalls auf der Wiegeliste ausgegeben.
Dies kann für die Traineransicht der JudoShiai-Webanzeige verwendet werden.

Bei Klick auf "PDF erzeugen" fragt der Helper nach dem Speicherort für die zu erstellende Wiegeliste und legt diese anschließend dort an.
Die erzeugte Wiegeliste wird außerdem im Standardprogramm für PDF-Dateien geöffnet.
Dazu muss ein solches Programm auf dem Computer installiert sein.
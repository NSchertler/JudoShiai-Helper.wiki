![Screenshot](img/club-ranking.jpg)

Im Abschnitt "Vereinswertung " kann eine punktebasierte Rangliste von teilnehmenden Vereinen erzeugt werden.
Konfigurierbar sind dabei die Punkte, die für die einzelnen Platzierungen vergeben werden.
Jeder Kämpfer, der eine Platzierung erreicht, trägt dabei die jeweiligen Punkte für seinen Verein bei.
Es ist unbedingt darauf zu achten, dass sich die Schreibweise von Vereinen nicht zwischen verschiedenen Kämpfern unterscheidet, da diese sonst als zwei unterschiedliche Vereine behandelt werden.

Im Bereich *Kategorien* zeigt der JudoShiai-Helper eine Übersicht über den Fortschritt der einzelnen Gewichtsklassen an.
Dabei werden die folgenden Zustände verwendet:
- *Noch nicht ausgelost*, falls für eine Gewichtsklasse noch keine Wettkampflisten erzeugt wurden.
- *Laufend*, falls die Kämpfe einer Gewichtsklasse noch nicht vollständig abgeschlossen sind.
- *Durchgekämpft*, falls zwar alle Kämpfe abgeschlossen sind, JudoShiai jedoch noch keine Platzierungen festgelegt hat. Dies sollte in neueren Versionen von JudoShiai nicht mehr vorkommen. In älteren Versionen wurden Platzierungen erst beim Drucken der Ergebnisse eingetragen.
- *Abgeschlossen*, falls die Platzierungen der Gewichtsklasse feststehen.

In die Punktewertung fließen nur *abgeschlossene* Altersklassen ein.

**Sonderfall Hansoku-Make**:
Im Fall von Hansoku-Make mit Turnierausschluss unterscheidet JudoShiai nicht, ob Platzierungen behalten werden oder nicht.
Das Verhalten von JudoShiai ist dabei nicht genau dokumentiert.
Beobachtungen zeigen, dass aktuelle Versionen auch ausgeschlossenen Kämpfern Platzierungen zuweisen (und bspw. auch Urkunden ausstellen).
Diese werden daher auch in der Vereinswertung mitgezählt, sodass diese bei Bedarf händisch korrigiert werden muss.

Im unteren Bereich des Fensters ist die aktuelle Vereinsrangliste zu finden.
Zu Erinnerung: Neue Kampfergebnisse im Turnier werden vom JudoShiai-Helper nicht automatisch geladen.
Dazu muss die Datei manuell neu geladen werden.
Die Liste kann mit einem Klick auf "PDF erzeugen" als PDF abgespeichert werden.
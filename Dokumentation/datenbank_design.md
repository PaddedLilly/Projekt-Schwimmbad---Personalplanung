
# **Datenbank-Design**
Die Haupttabellen sind Mitarbeiter und Schicht. Sie enthalten die meisten gespeicherten Daten.\
Sie sind mit n-zu-m-Beziehung verknüpft; ein Mitarbeiter arbeitet mehrere Schichten, eine Schicht umfasst mehrere Mitarbeiter. Um diese Beziehung darzustellen, wird die Hilfstabelle Besetzung genutzt.\
Eine Schicht muss, auch vor dem Zuweisen von Mitarbeitern, die Information enthalten, wie viele Mitarbeiter eines bestimmten Arbeitstyps benötigt werden. Dies wird in der Hilfstabelle Personalbedarf gespeichert.\
Eine Schicht hat mehrere Spalten an Personalbedarf, eine Spalte in Personalbedarf referenziert eine Schicht -> 1:m\
Eine Spalte im Personalbedarf definiert den Bedarf an einem Arbeitstyp, ein Arbeitstyp kann in meheren Bedarfen vorkommen -> 1:m.\
Die verschiedenen Arbeitstypen werden in einer eigenen Hilfstabelle gespeichert um Redundanz der Bezeichnung zu vermeiden.\
Ein Mitarbeiter hat genau einen Arbeitstyp, ein Arbeitstyp wird von mehreren Mitarbeitern ausgeführt -> 1:m.\
Die einzige Interesante Datentyp-Entscheidung die ich getroffen habe, sind Zeit- und Datumsstempel in Schicht. Eine Schicht beginnt an einem bestimmten Tag. Sie endet entweder am selben Tag oder am Folgetag, keine Schicht ist länger als 24 Stunden. Deshalb ist Speichern des Datums nur einmal nötig; es werden OnlyTime- und OnlyDate-Typen verwendet. Stattdessen hätte ich auch einen Int benutzen können, der die Länge der Schicht in Stunden beschreibt.
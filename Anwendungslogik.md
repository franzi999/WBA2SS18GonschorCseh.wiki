Das System wird wie geplant eine verteilte Anwendungslogik aufweisen. 

![Anwendungslogik](https://github.com/franzi999/Bilder/blob/master/Images/Untitled%20Diagram%20(1).jpg)

Wie in der Abbildung dargestellt, wird das System eine verteilte Anwendungslogik aufweisen. Die Datenbank wird mit dem Dienstgeber kommunizieren. Dort werden Quizfragen, wie deren Antworten und weitere Parameter (Level, Thema etc. ) abgespeichert.     
Der Dienstnutzer ist für die gesamte Ausführung des Quiz verantwortlich. So werden dort neue Fragen aufgerufen und beantwortete Fragen ausgewertet.     
Da das Quiz nicht nur Multiple-Choice Fragen sondern auch Textfragen beinhaltet, werden für deren Auswertung zwei APIs herangezogen, welche mit dem Dienstgeber kommunizieren. Sie extrahieren zum einen Keywords aus den Antworten, und zum anderen bewerten sie semantische Zusammenhänge der vorgegebenen Antwort und der Eingegebenen. 

Da wir den Nutzern nicht nur Multiple Choice Fragen ermöglichen möchten, sollen Fragen auch in Form von Antwortsätzen beantwortet werden können. Um die eingegebene Antwort des Nutzers mit dem Inhalt der zuvor angelegten Frage und Antwort abzugleichen, kommen zwei APIs in Frage, welche die eingegebenen Antworten auf ihre Semantik untersuchen. 
Um Fragen mit Textantworten auf ihre Richtigkeit zu überprüfen, kamen zum Einen Microsoft Azure und zum anderen Dandelion in Frage.
Beide wurden getestet und sind für die Überprüfung von Textantworten geeignet, wobei sich ihre Methoden unterscheiden.       
Microsoft Azure extrahiert Keywords aus einem Text. So könnte man die Keywords der festgelegten und der eingebenen Antwort miteinander vergleichen.      
Dandelion untersucht die semantische Übereinstimmung von zwei Texten und ermittelt dazu einen Score. Je höher dieser ist, um so größer ist die semantische Übereinstimmung der beiden Texte.     
Die Verwendung von Dandelion ist für unser Projekt sinnvoller, da eine Antwort auch passen kann, selbst wenn sie nicht die exakten Keywords wie die vorgegebene Antwort enthält. Mit Microsoft Azure besteht nur die Möglichkeit, die Richtigkeit auf Grund der Keywords zu bewerten. Dies ist zu ungenau.      
      
Die Keyword Extraktion von Mircosoft Azure konnten wir jedoch gut für die Zuweisung von Schwierigkeitsgraden unserer Fragen verwenden. Je umfangreicher eine Antwort ist, also je mehr Keywords sie beinhaltet, um so schwieriger ist es diese korrekt zu beantworten. Daher ziehen wir die Keywords zur Berechnung der "Level" unserer Textantworten heran.     
       
Folgende Daten gibt die extract Keywords API von Microsoft Azure aus:           
![Microsoft Azure](https://github.com/franzi999/Bilder/blob/master/Images/azure.JPG)        
          
       
Und folgende Daten gibt Dandelion zum ermittelten Score aus:     
![Dandelion](https://github.com/franzi999/Bilder/blob/master/Images/dandelion.JPG)   

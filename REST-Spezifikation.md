|  Ressource | Pfad |  Methode | Semantik  | Content-Type Request  |  Content-Type Response |
|---|---|---|---|---|---|
|User| /registration | POST   |  Legt User in der Datenbank an | application/json  | application/json  |
|User| /login | POST   |  Login Daten werden übermittelt | application/json  | application/json  |
|Question/MCQuestion| /quiz/getQuestions + token| GET  |  Ruft alle Fragen des Quiz auf | application/json  |  application/json |
|  Question | /addQuestion + token |  POST | Legt eine Frage mit Textantwort an. | application/json  |  application/json |
| MCQuestion | /addMcQuestion + token| POST | Legt eine Multiple-Choice Frage an | application/json  |  application/json |

Der Aufbau der URLs ist noch nicht ganz REST konform und wird überarbeitet. 
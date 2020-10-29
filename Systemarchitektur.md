![](https://github.com/ramichr/CRANACH/blob/master/uploads/Architektur.PNG)

Im Folgenden wird die übergreifende System-Architektur beschrieben. Das benutzte Technolgien Stack kann man anhand von 4 Technologien definieren: 
*  **Reactjs** Zum Frontend, in dem die Daten abfragen mihilfe von Axios Bibliothek stattfinden und die Benutzeroberfläsche gerendert wird.
*  **NodeJs Express** für das Backend in dem die daten bearbeitet werden und zurück an den Client gesendet werden.
*  **Elasticsearch** is sowohl die Suchmaschine  als auch die Datenbank. 
*  Zur vermeidung von Anwendungbereitstellung und Umgebungsprobleme bei der Entwicklung, wurde die Technologie **Docker** eingesetzt, worin das gesamte Projekt läuft.
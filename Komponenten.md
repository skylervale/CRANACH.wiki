Da für die Umsetzung des Frontends React verwendet wurde, ergab sich eine React-Frontend-Architektur.

Für die Erstellung der React-App wurde [Create React App](https://github.com/facebook/create-react-app) verwendet, woraus sich bereits eine Grundstruktur und Architektur ergab.

Grundsätzlich ist das Projekt so aufgebaut, dass jede Seite als Hauptkomponente ihre eigenen Komponenten in einem Ordner verwaltet, wobei Seiten grob den jeweiligen Microservices entsprechen. Zusätzlich gibt es allgemeine Komponenten, die von Komponenten unterschiedlicher Seiten genutzt werden.

Nachfolgend eine Liste der Hauptkomponenten sowie einer kurzen Beschreibung.


| Komponente      | Beschreibung                                                                                                                        |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Appbar          | Die Appbar enthält oben links den Namen der App und oben rechts das Suchtextfeld und den Suchfilter.                                |
| Content         | |
| Copyright       | |
| Hamburgermenu   | |
| Mediacard       | |
| FilterDrawer    | |
| Paintinglist    | |
| Gallery         | |
| Timeline        | |
| Videoplayer     | |
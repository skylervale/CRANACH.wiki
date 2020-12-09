Elasticsearch Client enthält Helper-Funktionen, die Alle Interaktionen mit den Daten vermittelt.

1. getClient : Gibt eine neue Elasticsearch-Instanz zurück, mit der Requests zur Suche bzw zur Filterung durchführen werden 
2. search : sucht anhand von Indexnamen und angegebener Query die gewünschten Ergebnisse.
* Params:  index: Indexname (erforderlich), body: enthält die Such/filterQuery 
3. findOne: sucht nach einem Werk mit der Doc_id. (Elastcisearch document_id).
* Params:  index: Indexname (erforderlich)
4. createBoolQuery : erstellt eine neue Query 
* Params:  size : Anzahl von Ergebnisse. (optional int, default= 500), 
           scoreSort: ein Bool-parameter, um zu bestimmen , ob die Ergebnisse nach einem Scorewert sortiert werden (optional bool)
5. addShouldBooleanQuery : fügt ein Should-Query-teil zu der aktuellen Query hinzu.
* Params:  queryObject: enthält die Such/filterQuery 
           minimumShouldmatch: (optional, default = 1) 
6. addShouldClause : fügt eine Should-Klausel zur Query hinzu.
* Params:  size : Anzahl von Ergebnisse. default: 500 (optional int), 
           scoreSort: ein Bool-parameter, um zu bestimmen , ob die Ergebnisse nach einem Scorewert sortiert werden (option
7. addFilter : fügt die Query einen neunen Filter hinzu.
* Params:  queryObject : die Query, die zu bearbeiten ist.
           filterObject: den ganzen Filterobjekt als javascript objekt
Elasticsearch Client enthält Helper-Funktionen, die Alle Interaktionen mit den Daten vermittelt.

1. **getClient:** Gibt eine neue Elasticsearch-Instanz zurück, mit der Requests zur Suche bzw zur Filterung durchführen werden. <br><br> 
2. **search:** sucht anhand von Indexnamen und angegebener Query die gewünschten Ergebnisse.
    * **_Params:_**  index: Indexname (erforderlich), body: enthält die Such/filterQuery <br><br>

3. **findOne:** sucht nach einem Werk mit der Doc_id. (Elastcisearch document_id).
    * **_Params:_**  index: Indexname (erforderlich) <br><br>

4. **createBoolQuery:** erstellt eine neue Query 
    * **_Params:_**  size : Anzahl von Ergebnisse. (optional int, default= 500), scoreSort: ein Bool-parameter, um zu bestimmen , ob die Ergebnisse nach einem Scorewert sortiert werden (optional bool) <br><br>

5. **addShouldBooleanQuery:** fügt ein Should-Query-teil zu der aktuellen Query hinzu.
    * **_Params:_**  queryObject: enthält die Such/filterQuery 
           minimumShouldmatch: (optional, default = 1) <br><br>

6. **addShouldClause:** fügt eine Should-Klausel zur Query hinzu.
    * **_Params:_**  size : Anzahl von Ergebnisse. default: 500 (optional int), scoreSort: ein Bool-parameter, um zu bestimmen , ob die Ergebnisse nach einem Scorewert sortiert werden (optional bool) <br><br>

7. **addFilter:** fügt die Query einen neunen Filter hinzu.
    * **_Params:_**  queryObject : die Query, die zu bearbeiten ist.
           filterObject: den ganzen Filterobjekt als javascript objekt <br><br>
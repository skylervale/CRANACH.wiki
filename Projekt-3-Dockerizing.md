Auf dieser Seite wird beschrieben, wie mit Cranach Timeline gestartet und über Docker ausgeführt werden kann.

Alle Elemente des Projekts (Client, Sever und Elasticsearch) werden als Docker-Container entwickelt, sodass nur Docker (mit Docker Compose) installiert werden muss, um die Umgebung zu starten.

Um zu starten, muss das `CRANACH`-Repository geklont oder heruntergeladen werden. Anschließend muss in den Ordner `cranach-timeline-code` gewechselt werden, in dem der Code existiert.  Nun kann die Umgebung bereits mit Docker Compose gestartet werden. Dazu öffnet man ein Terminal und gibt `docker-compose up -d --build` ein, um die Docker-Images des Clients, des Servers und der Elasticsearch zu erstellen. Dies wird beim ersten Mal ein wenig dauern, da alle Docker-Images erstmal heruntergeladen werden müssen. Danach sollten Sie in der Lage sein, auf den Client über http://localhost:3000 zuzugreifen. Die Ports der einzelnen Dienste sind in der folgenden Tabelle aufgeführt.

| **Dienst** | **Port** |
| ------ | ------ |
| [Client](https://github.com/skylervale/CRANACH/tree/master/cranach-timeline-code/client) | 3000 |
| [Server](https://github.com/skylervale/CRANACH/tree/master/cranach-timeline-code/server) | 9000 |
| [Elasticsearch](https://github.com/skylervale/CRANACH/blob/master/cranach-timeline-code/elasticsearch.yml) | 9200 |


Um das System im Hintergrund laufen zu lassen, wurde ein `Makefile` erstellt, das die Ausführung der folgenden Befehle mit dem Terminal erleichtert:
* `make start`: um den Befehl `docker-compose up -d --build` auszuführen, der die Container baut und startet.
* `make stop`: um den Befehl `docker-compose stop` auszuführen, der die Container stoppt.
* `make restart`: um die 2 vorherigen Befehle `make stop` und `make start` auszuführen, wodurch alle Container neu gestartet werden.


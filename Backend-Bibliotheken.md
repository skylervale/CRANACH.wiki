Während der Implementierung des Backends wurden einige Bibliotheken verwendet.

## Dependencies:

* **cors:** "CORS" steht für [Cross-Origin Resource Sharing](https://www.npmjs.com/package/cors). Es ermöglicht es, Anfragen von einer Website an eine andere Website im Browser zu stellen, was normalerweise durch eine andere Browser-Policy, die sogenannte Same-Origin Policy (SOP), verboten ist.

* **elasticsearch:** [ElasticSearch (ES)](https://www.elastic.co/) ist eine verteilte Open-Source-Suchmaschine, die auf Apache Lucene aufbaut. Sie ist in Java aufgebaut. Sie erlaubt es, unstrukturierte Daten im JSON-Format zu speichern, was sie auch zu einer NoSQL-Datenbank macht.  Es ist in der Lage, schnelle Suchantworten zu erzielen, da es nicht den Text direkt durchsucht, sondern stattdessen einen Index durchsucht. Darüber hinaus unterstützt es die Volltextsuche, die vollständig auf Dokumenten statt auf Tabellen oder Schemas basiert.

* **express:** [Express](https://expressjs.com/) ist ein node.js-Server-Framework zum Erstellen einer Webanwendung. Es enthält ein Middleware-Framework und ist das Standard-Server-Framework für node.js. Mit dem Express-Framework ist es einfach, eine Webanwendung zu erstellen. Es kann auch mehrere Arten von Anfragen wie GET, PUT, POST und DELETE ausführen.

## devDependencies:

* **nodemon:** [Nodemon](https://github.com/remy/nodemon) ist ein Werkzeug, das alle Änderungen im Quellcode überwacht und den Server automatisch neu startet.
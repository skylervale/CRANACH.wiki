Für den Einsatz der Website wurden verschiedene Versuche durchgeführt, um zur bestmöglichen Lösung zu kommen.

## Erster Versuch: Heroku Deployment
Heroku war unsere erste Auswahl für das Deployment, da es zwei Möglichkeiten bietet, mit Docker zu deployen.
* Mit der Container Registry können Sie Pre-built Docker-Images auf Heroku bereitstellen.
* Docker-Images können mit heroku.yml für die Bereitstellung auf Heroku erstellt werden.

Elasticsearch wurde in diesem Projekt mit Docker verwendet, was im kostenlosen Plan von Heroku nicht möglich ist.

### Deployment logs
![Aktivität](https://github.com/skylervale/CRANACH/blob/master/uploads/heroku-build-failed-activity.png)
![Logs](https://github.com/skylervale/CRANACH/blob/master/uploads/heroku-build-failed.png)

### Dokumentation
[Deploying with Docker](https://devcenter.heroku.com/categories/deploying-with-docker)

### Serverpreise
[Preise](https://www.heroku.com/pricing)

## Zweiter Versuch: AWS amazon
Wie bereits erwähnt, war es uns nicht erlaubt, Elasticsearch mit Docker auf Heroku zu verwenden. Daher wollten wir AWS als mögliche Lösung für die Verwendung von Elasticsearch und die Nutzung von Docker auf Heroku nehmen.

AWS bietet Ihnen einen Pay-as-you-go-Ansatz für die Preisgestaltung von über 160 Cloud-Services. Das bedeutet, dass wir nur für die einzelnen Services zahlen, die wir benötigen, solange wir sie nutzen, ohne langfristige Verträge oder komplexe Lizenzierung und ohne zusätzliche Kosten oder Kündigungsgebühren. 

Dieser Versuch, sowohl Heroku als auch AWS zu kombinieren, war jedoch aufgrund eines Sicherheitsproblems zwischen den beiden Diensten unmöglich, das durch ein fehlendes SSL-Zertifikat verursacht wurde.

### Dokumentation
[Elasticsearch Service](https://aws.amazon.com/fr/elasticsearch-service/)
[Getting Started](https://aws.amazon.com/fr/elasticsearch-service/getting-started/)

### Serverpreise
[Preise](https://www.heroku.com/pricing/)

## Dritter Versuch: Google Cloud Plattform
Nach 2 fehlgeschlagenen Versuchen haben wir versucht, die Google Cloud Platform für die Bereitstellung zu verwenden. Dies war nicht erfolgreich, da der Server ständig neu geladen wurde und elasticserach nicht unterstützt wurde. Abgesehen davon waren die Preise von GCP ein bisschen teuer.

## Berichte
![Google Cloud Reports](https://github.com/skylervale/CRANACH/blob/master/uploads/google-cloud-reports.png)

### Dokumentation
[Google Compute Engine](https://console.cloud.google.com/compute)
[Kubernetes Engine - Hello App](https://cloud.google.com/kubernetes-engine/docs/tutorials/hello-app)

### Serverpreise
[Preise](https://cloud.google.com/compute/all-pricing)

## Letzter Versuch (Lösung): netcup
Es wurde beschlossen, netcup für das Deployment zu verwenden. netcup unterstützt Docker und Elasticsearch und bietet seine Dienste zu günstigen Preisen an. Der Server kostet 2,69€ pro Monat und wir zahlen alle 6 Monate einen Gesamtbetrag von 16,14€.

![Netcup](https://github.com/skylervale/CRANACH/blob/master/uploads/netcup-pricing.png)

### Dokumentation
[Netcup](https://www.netcup.de/)
[Forum](https://forum.netcup.de/administration-eines-server-vserver/vserver-server-kvm-server/)

### Serverpreise
[Preise](https://www.netcup.de/vserver/vps.php)

### Deployement-Schritte auf dem Netcup-Server
1. Das Repository auf dem Server clonen:<br>
`git clone https://github.com/skylervale/CRANACH.git`
1. Das Projekt Starten mit dem Command in dem Ordner https://github.com/skylervale/CRANACH/tree/master/cranach-timeline-code <br>
`make start `


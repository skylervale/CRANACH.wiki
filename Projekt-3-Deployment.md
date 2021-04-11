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








































<!--- Für die Bereitstellung unseres Projekts werden wir die [Google Cloud Platform](https://cloud.google.com/) verwenden.

<p align="center">
	<kbd>
  		<img width="40%" src="https://miro.medium.com/max/12516/1*CMz4r3-pEFp3Po6oHv-JxQ.png">
	</kbd>
</p>
<br>

## Was ist Google Cloud Platform:
Google Cloud Platform ist ein Anbieter von Computing-Ressourcen für die Bereitstellung und den Betrieb von Anwendungen im Web. Seine Besonderheit ist die Bereitstellung eines Raums für Einzelpersonen und Unternehmen, um Software zu erstellen und auszuführen, und es nutzt das Web, um sich mit den Nutzern dieser Software zu verbinden.

## Vorteile des Google Cloud Platforms:
Google Cloud Platform bietet einige Vorteile für seine Nutzer. 
* **Bessere Kosten als bei anderen Hosting-Plattformen:** 
Google rechnet in Schritten von einer Minute ab (mit einer Mindestgebühr von 10 Minuten), was bedeutet, dass die Nutzer nur für die genutzte Rechenzeit bezahlen. Außerdem bietet **GCP** reduzierte Preise für lang laufende Workloads, ohne dass eine vorherige Verpflichtung erforderlich ist. Zum Beispiel erhalten Benutzer einen Rabatt, wenn sie VMs für einen Monat nutzen. Bei **AWS** beispielsweise sind Vorauszahlungen erforderlich, um die Rabatte in Anspruch nehmen zu können, und **Azure** bietet nur einen Rabatt von 5 % bei einer Vorauszahlung von 12 Monaten.

* **Die Automatisierung der Bereitstellung von modernen Anwendungen:** 
Eine App besteht aus vielen Komponenten, weshalb manche Entwickler es vorziehen, ihre Apps zunächst in der Cloud zu bauen ("Cloud-native"). Google ist der Erfinder von Kubernetes, einem Organizer für Anwendungen, die aus vielen Komponenten bestehen. 

* **Freundlichere Dokumentation für erstmalige Benutzer:** 
GCP bietet Schritt-für-Schritt-Beispiele für die Ausführung vieler der häufigsten Aufgaben.

## Bereitstellung mit Google Cloud:
Für das Deployment mit Google Cloud Platform: 
  * Docker-Images werden lokal erstellt.
  * dann in einen Bucket gepusht.








Nach einer Suche auf mehreren Deployment-Plattformen haben wir herausgefunden, dass die meisten von ihnen kostenpflichtig sind.  In diesem Fall haben wir uns für die günstigste unter allen entschieden. 
Wir haben uns für [Amazon web Services](https://aws.amazon.com/de/elasticsearch-service/pricing/) für die Bereitstellung von [ElasticSearch](https://www.elastic.co/de/pricing/) anstelle von Heroku entschieden, da die Abrechnung nach der Anzahl der Anfragen erfolgt, die auf dem Server aufgerufen werden, und nicht nach einer monatlichen Abrechnung auf Heroku.
<br>
* **Heroku: für Server und Frontend:** <br>
![Heroku Pricing](https://lh3.googleusercontent.com/-SUlQJcn33_s/X9n09Sfx0_I/AAAAAAAAANU/vlrOATtHWC4L7u3N9Oczx0seWvpp9LnMACK8BGAsYHg/s0/2020-12-16.png)
> Heroku Pricing. <br> 
> Quelle: [https://www.heroku.com/pricing](https://www.heroku.com/pricing)

* **Amazom Web Server für ElasticSearch:** Hier ist das [link](https://aws.amazon.com/de/elasticsearch-service/pricing/) für die Preisliste

* **Google Cloud Containers:**<br>
![Google Cloud Containers](https://lh3.googleusercontent.com/-tAYSD3B0Mk8/X9nxHkNtkxI/AAAAAAAAFP4/SABlOWpNYuMykZWZGCEfGzAqP6mDZ27tgCK8BGAsYHg/s0/2020-12-16.png)
> Preisliste für Google Cloud Containers. <br> 
> Quelle: [https://cloud.google.com/storage/pricing](https://cloud.google.com/storage/pricing)

* **Finale Entscheidung:** 

Schließlich entschieden wir uns, sowohl Elasticsearch, Nodejs-Server als auch Reactjs-Client auf der gleichen Hosting-Plattform einzusetzen. Das ist Amazon Web Services, es wird uns eine 1-Jahres-Testlizenz zur Verfügung stellen.
[Link](https://aws.amazon.com/free/?trk=ps_a134p000003yhYuAAI&trkCampaign=acq_paid_search_brand&sc_channel=ps&sc_campaign=acquisition_DACH&sc_publisher=google&sc_category=core-main&sc_country=DACH&sc_geo=EMEA&sc_outcome=Acquisition&sc_detail=%2Baws&sc_content=Brand_Core_aws_bmm&sc_matchtype=b&sc_segment=456911458974&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Core-Main|Core|DACH|EN|Text&s_kwcid=AL!4422!3!456911458974!b!!g!!%2Baws&ef_id=CjwKCAiA_eb-BRB2EiwAGBnXXu09FLl78gpfu2hAgj9Z9V-TBQyp9HxCmGYe72pr6dppcBzsPORmCBoCuN0QAvD_BwE:G:s&s_kwcid=AL!4422!3!456911458974!b!!g!!%2Baws&all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc) zu aws Perisen --->
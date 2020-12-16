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
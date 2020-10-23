# Technologien Recherche

Nachdem wir unser Projektziel identifiziert haben, haben wir verschiedene Technologien verglichen, für die Frontend, Backend, Datenbank sowie die Containerisierung der Anwendung recherchiert und anhand mehrerer projektrelevanter Kriterien ausgewählt wurden.

##  1. Frontend

Wir werden drei sehr beliebte und am meisten gewünschte Frameworks für das Jahr 2020 vergleichen: React.js, Vue.js und Angular. Dies sind einige der populärsten Frameworks, die es Entwicklern ermöglichen, komplexe und moderne Benutzeroberflächen im Web zu erstellen. 

### Überblick über die Frameworks

**[Angular](https://angular.io/)** wurde 2010 von Google entwickelt. Es ist ein Open-Source-JavaScript-Framework, das in erster Linie für die Entwicklung von Single-Page-Anwendungen konzipiert wurde. Das Hauptziel von Angular ist es, die Zahl der basierten Browser-Anwendungen zu erhöhen sowie das Testen und die Entwicklung zu vereinfachen. Im Jahr 2016 veröffentlichte Google Angular2. Angular wird von Organisationen wie The Guardian und Weather.com verwendet.

**[React](https://reactjs.org/)** ist eine Open-Source JavaScript-Bibliothek, die 2013 von Facebook erstellt wurde und React intern nutzt. React wird von großen Unternehmen wie Facebook, Twitter, Whatsapp, Instagram, Microsoft, Slack, Asana, Airbnb und anderen genutzt.

**[Vue](https://vuejs.org/)** (oder Vue JS ) ist ein Open-Source-JavaScript-Framework zur Erstellung von Benutzeroberflächen, das 2014 von einem ehemaligen Google-Mitarbeiter Evan You veröffentlicht wurde. In den letzten drei Jahren hat Vue an Popularität gewonnen, und die Gemeinschaft der Unterstützer wächst weiter. Vue wird von bekannten Unternehmen wie Facebook, Alibaba, Netflix, Xiaomi, GitLab genutzt.


### Popularität im Jahr 2020

Um eine bessere Meinung darüber zu haben, was wir in unserer Frontend-Entwicklungsphase verwenden sollten, haben wir uns das beliebteste Framework im Jahr 2020 angesehen und unsere Entscheidung auf der Grundlage von Statistiken über die Nutzung und das Herunterladen dieser Frameworks getroffen.

![npm_dowloads](https://github.com/ramichr/CRANACH/blob/master/uploads/loved-framworks.PNG)
> Quelle: https://insights.stackoverflow.com/survey/2019#technology

Laut den Ergebnissen der Stack Overflow Developer Survey 2019 ist React bei den Entwicklern am beliebtesten (74,5%), gefolgt von Vue.js (73,6) und erst danach Angular.js (57,6%).


![](https://github.com/ramichr/CRANACH/blob/master/uploads/downloads.PNG)
> Quelle: https://npm-stat.com/charts.html?package=react&package=vue&package=angular

Die Download-Rate pro Monat (von 01.2019 bis 03.2020) ist deutlich höher als bei Angular und Vue.js. 

### Lernkurve

![](https://github.com/ramichr/CRANACH/blob/master/uploads/learning-curve.PNG)

<br>

_**Vergleichende Tabelle**_

| **Technologie**|**Angular**| **React**| **Vue.js**|
| ------ | ------ | ------ | ------ |
| Art der Technologie | MVC Framework | JavaScript Library | MVVM framework |
| Gründer | Google | Facebook | Ehemaliger Google-Mitarbeiter: Evan You | 
| Geschrieben in | TypeScript | JavaScript | JavaScript | 
| Datum | 2010 (Angular2 in 2016) | 2013 | 2014 | 
| Popularität | Bleibt bei Entwicklern über einen langen Zeitraum hinweg beliebt | Die Beliebtesten | Schneller Anstieg der Popularität |
| Leistung | Niedrig | Hoch | Hoch | 
| Größe | 500KB | 100KB | 80KB | 
| Unternehmen, die es nutzen | Guardian, Lego, Nike, Paypal, Weather.com | Facebook, WhatsApp, Netflix, Yahoo, Microsoft, Instagram, NY Times, Dropbox | Facebook, Alibaba, Netflix, Xiaomi, GitLab | 
| Lernkurve | Eine steile Lernkurve | Einfacher als Angular, aber ständig aktualisiert | Kleine Lernkurve | 

### Fazit

Den Statistiken zufolge hat React in den letzten Jahren im Vergleich zu AngularJS und Vue.js eine höhere Popularität, eine bessere steilere Lernkurve und mehr Downloads. Mit diesen Ergebnissen werden wir React als unser Frontend-Framework für dieses Projekt verwenden.

##  2. Backend

Für das Backend haben wir entschieden, bei der Entwicklung **[Node.js](https://nodejs.org/en/)** und **[Express](https://expressjs.com/)** zu verwenden. Node.js wird verwendet, um Anwendungen zu entwickeln, die unter Windows, MacOS und Linux laufen. Es ist ein gutes Werkzeug sowohl für das Hosting als auch für den Betrieb eines Webservers für eine React-Anwendung. Dafür gibt es zwei Hauptgründe:

* Node.js arbeitet zusammen mit der NPM-Registrierung (Node Package Manager), um jedes Paket einfach über die NPM-CLI zu installieren.
* Node.js bündelt eine React-Anwendung in einer einzigen Datei zur einfachen Kompilierung unter Verwendung mehrerer Node-Module.  

Außerdem, Node.js ist eine Open-Source-Programmiersprache, die auf der V8 JavaScript Engine in Google Chrome aufbaut. Da sie die JavaScript-Sprache beibehält, muss weniger Code dupliziert werden, wodurch der Entwicklungsprozess und die Entwicklungszeit reduziert werden. 

##  3. Bereitstellung

Für die Bereitstellung unserer Website haben wir uns für die Verwendung von **[Docker](https://www.docker.com/)** entschieden. Docker ist eine Open-Source-Plattform zur Containerisierung. Docker ermöglicht es Entwicklern, Anwendungen in Containern zu verpacken. Bei Containern handelt es sich um standardisierte, ausführbare Komponenten, die den Quellcode der Anwendung mit allen Betriebssystem-Bibliotheken und Abhängigkeiten kombinieren, die erforderlich sind, um den Code in jeder Umgebung auszuführen.

Docker erleichtert, vereinfacht und sichert den Bau, den Einsatz und die Verwaltung von Containern. Es handelt sich im Wesentlichen um ein Toolkit, das es Entwicklern ermöglicht, Container mit einfachen Anweisungen zu erstellen, bereitzustellen, auszuführen, zu aktualisieren und zu stoppen.

##  4. Elastic Search




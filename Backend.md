Für das Backend haben wir entschieden, bei der Entwicklung **[Node.js](https://nodejs.org/en/)** und **[Express](https://expressjs.com/)** zu verwenden. Node.js wird verwendet, um Anwendungen zu entwickeln, die unter Windows, MacOS und Linux laufen. Es ist ein gutes Werkzeug sowohl für das Hosting als auch für den Betrieb eines Webservers für eine React-Anwendung. Dafür gibt es zwei Hauptgründe:

* Node.js arbeitet zusammen mit der NPM-Registrierung (Node Package Manager), um jedes Paket einfach über die NPM-CLI zu installieren.
* Node.js bündelt eine React-Anwendung in einer einzigen Datei zur einfachen Kompilierung unter Verwendung mehrerer Node-Module.  

Außerdem, Node.js ist eine Open-Source-Programmiersprache, die auf der V8 JavaScript Engine in Google Chrome aufbaut. Da sie die JavaScript-Sprache beibehält, muss weniger Code dupliziert werden, wodurch der Entwicklungsprozess und die Entwicklungszeit reduziert werden. 

###  Bereitstellung

Für die Bereitstellung unserer Website haben wir uns für die Verwendung von **[Docker](https://www.docker.com/)** entschieden. Docker ist eine Open-Source-Plattform zur Containerisierung. Docker ermöglicht es Entwicklern, Anwendungen in Containern zu verpacken. Bei Containern handelt es sich um standardisierte, ausführbare Komponenten, die den Quellcode der Anwendung mit allen Betriebssystem-Bibliotheken und Abhängigkeiten kombinieren, die erforderlich sind, um den Code in jeder Umgebung auszuführen.

Docker erleichtert, vereinfacht und sichert den Bau, den Einsatz und die Verwaltung von Containern. Es handelt sich im Wesentlichen um ein Toolkit, das es Entwicklern ermöglicht, Container mit einfachen Anweisungen zu erstellen, bereitzustellen, auszuführen, zu aktualisieren und zu stoppen.

###  Elastic Search
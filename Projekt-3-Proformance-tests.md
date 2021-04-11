Mit höhem Verkehr und großen Datensätze können Performance-Probleme entstehen und die lange Loading Zeiten können einen negativen Einfluss auf die UX nehmen. dafür ist die Bibliothek loadtest eingesetzt.
 
loadtest: ermöglicht das Load-Testing von API Routes mit n Requests. Die Ergebnisse der Tests sind dafür entscheidend, ob eine Caching-Ebene nötig ist.

Der Server unterstützt bis zu 50 rps (Requests per second). Über 50 rps ist der Server langsam und benötigt mehr als 10 Sekunden, um eine Antwort zurückzugeben. Dies wird in den Ergebnissen unten gezeigt.

* **Befehl:** loadtest http://v2202101139598140731.supersrv.de:9000/graphics/timeline -t 20 -c 10 --rps 50 <br>
![](https://github.com/skylervale/CRANACH/blob/master/uploads/UX-UI%20improvements/loadtest1.PNG) <br>


* **Befehl:** loadtest http://v2202101139598140731.supersrv.de:9000/graphics/timeline -t 20 -c 10 --rps 60 <br>
![](https://github.com/skylervale/CRANACH/blob/master/uploads/UX-UI%20improvements/loadtest2.PNG) <br>


* **Befehl:** loadtest http://v2202101139598140731.supersrv.de:9000/graphics/timeline -t 20 -c 10 --rps 100 <br>
![](https://github.com/skylervale/CRANACH/blob/master/uploads/UX-UI%20improvements/loadtest3.PNG) <br>


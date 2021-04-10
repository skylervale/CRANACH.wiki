Mit höhem Verkehr und großen Datensätze können Performance-Probleme entstehen und die lange Loading Zeiten können einen negativen Einfluss auf die UX nehmen. dafür ist die Bibliothek loadtest eingesetzt. 
loadtest: ermöglicht das Load-Testing von API Routes mit n Requests.
Die Ergebnisse der Tests sind dafür entscheidend, ob eine Caching-Ebene nötig ist.

loadtest http://v2202101139598140731.supersrv.de:9000/graphics/timeline -t 20 -c 10 --rps 50
# Paintings

## 1) Request URL:  ```/paintings/timeline```

**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/paintings/timeline`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
   1500:[
      {
        id: "document_id",
        dating: {},
        titles: {},
        images: {}
      }
   ],
   1505:[
      {
        id: "document_id_2",
        dating: {},
        titles: {},
        images: {}
      }
   ]
}
```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Informationen:
* **_ID:_** ist die Elasticsearch-Dokument-ID
* **_Titles:_** enthält einen oder mehrere Titel
* **_Dating:_** enthät die Entstehungsjahr
* **_Images:_** enthält das Bild des Gemäldes


## 2) Request URL:  ```/paintings/search```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/paintings/search`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
 0: [
      additionalTextInformation: [],
      bibliography: "",
      catalogWorkReferences: [],
      classification: {classification: ""},
      dating: {dated: "", begin: 0000, end: 0000, remarks: "", historicEventInformations: []},
      description: "",
      dimensions: "",
      exhibitionHistory: "",
      id: "",
      images: {infos: {maxDimensions: {width: 0000, height: 0000}},…},
      inscription: "",
      inventoryNumber: "",
      involvedPersons: [,…],
      involvedPersonsNames: [,…],
      isBestOf: false,
      keywords: [{type: "", term: "",… }],
      langCode: "de",
      locations: [{type: "", term: "",…}],
      markings: "",
      medium: "",
      objectId: 000000,
      objectName: "",
      owner: "",
      provenance: "",
      publications: [{title: "", pageNumber: "", referenceId: ""}],
      references: [],
      relatedWorks: "",
      repository: "",
      restorationSurveys: [],
      secondaryReferences: [],
      signature: "",
      sortingNumber: "",
      structuredDimension: {element: "", width: "", height: ""},
      titles: [{type: "", title: "", remarks: ""}]
    ],
 1: [...],
 2: [...]
}
```
Durch Eingabe in das Suchfeld gibt die Abfrage eine Liste von Gemälden über das eingegebene Detail zurück. Sie enthält eine Tabelle von Objekten, die die Details jedes Gemäldes enthält. Detaillierte Informationen über die Antwort finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**


## 3) Request URL:  ```/paintings/getFilters```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/paintings/getFilters`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
    artists: [
           "Lucas Cranach der Ältere",
           "Werkstatt Lucas Cranach der Ältere",
           "Lucas Cranach der Jüngere",
           "Werkstatt Lucas Cranach der Jüngere",
           "Anonymer Meister der Cranach-Werkstatt",
           "Hans Cranach",
           "Meister der Gregorsmesse",
           "Meister des Pflockschen Altars",
           "Simon Franck"
    ],

    classifications: [
           "Malerei", 
           "Druckgrafik",
           "Druck- und Schriftgut",
           "Gemälde"
    ],

    locations: [
           "Dresden",
           "Berlin",
           "Wien", 
           "Aschaffenburg",
           "Coburg",
           "Leipzig",
           "Wittenberg",
           "Weimar",
           "Grunewald",
           "Gotha"
    ],

    mediumValues: [
           "Malerei auf Holz",
           "Malerei auf Leinwand",
           "Malerei auf Leinwand auf Holz",
           "Malerei auf Pergament"
    ],

    owners: [
           "Privatbesitz",
           "Kunsthistorisches Museum, Wien",
           "Bayerische Staatsgemäldesammlungen",
           "Staatliche Museen zu Berlin, Gemäldegalerie",
           "Kunstsammlungen der Veste Coburg, Coburg",
           "Klassik Stiftung Weimar, Museen",
           "Ev. Kirchgemeinde St. Johannis und St. Marien, Dessau",
           "Staatliche Kunsthalle Karlsruhe",
           "Stiftung Schloss Friedenstein, Gotha"
    ],

    repositories: [
           "Privatbesitz",
           "Kunsthistorisches Museum, Wien",
           "Staatliche Kunstsammlungen Dresden",
           "Kunstsammlungen der Veste Coburg, Coburg",
           "Staatsgalerie im Schloss Johannisburg, Aschaffenburg",
           "Gemälde nicht erhalten",
           "Staatliche Museen zu Berlin, Gemäldegalerie",
           "Germanisches Nationalmuseum, Nürnberg",
           "Klassik Stiftung Weimar, Museen",
           "Jagdschloss Grunewald"
    ]        
}
```
Wenn man auf das Symbol auf der rechten Seite der Navigationsleiste klickt, wird ein Suchfilter eingeblendet. Es enthält verschiedene Suchoptionen für die Benutzer. Die Antwort gibt eine Liste von Gemälden basierend auf den gewünschten Suchfiltern zurück. Detaillierte Informationen über die Abfrage finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**

## 4) Request URL:  ```/paintings/getPainting```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/paintings/getPainting`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
      additionalTextInformation: [{type: "Beschreibung/ Interpretation/ Kommentare",…}],
      bibliography: "",
      catalogWorkReferences: [],
      classification: {classification: ""},
      dating: {dated: "", begin: 0000, end: 0000, remarks: "",…},
      description: "",
      dimensions: "",
      exhibitionHistory: "",
      images: {infos: {maxDimensions: {width: 2125, height: 2922}},…},
      inscription: "",
      inventoryNumber: "",
      involvedPersons: [{id: "", role: "", name: "", prefix: "", suffix: "",…}],
      involvedPersonsNames: [,…],
      isBestOf: true,
      keywords: [{type: "", term: "",…}, {type: "", term: "",…},…],
      langCode: "de",
      locations: [{type: "", term: "",…},…],
      markings: "",
      medium: "",
      objectId: 000000,
      objectName: "",
      owner: "",
      provenance: "",
      publications: [{title: "", pageNumber: "000", referenceId: "000"},…],
      references: [],
      relatedWorks: "",
      repository: "",
      restorationSurveys: [{type: "", project: "", overallAnalysis: "", remarks: "",…},…],
      secondaryReferences: [{text: "", inventoryNumber: "", remark: ""}],
      signature: "",
      sortingNumber: "",
      structuredDimension: {element: "", width: "0.00", height: "00.00"},
      titles: [{type: "Titel", title: "", remarks: ""},…],
}
```
Die folgende Abfrage enthält die Details zu einem einzelnen Gemälde. Detaillierte Informationen über die Abfrage finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**























































































<br>
<br>

# Graphics

## 1) Request URL: ```/graphics/timeline ```

**_Method:_**
`GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/timeline`)
```
**_Example Response:_** <br>
Code: `200`

```javascript
{
   1506:[
      {
        id: "document_id",
        dating: {},
        titles: {},
        images: {}

      }
   ],
   1509:[
      {
        id: "document_id_2",
        dating: {},
        titles: {},
        images: {}

      }
   ]
}
```
Diese Abfrage gibt eine Liste von Grafiken zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Grafiksobjekt enthält die folgenden Informationen:
* **_ID:_** ist die Elasticsearch-Dokument-ID
* **_Titles:_** enthält einen oder mehrere Titel
* **_Dating:_** enthät die Entstehungsjahr
* **_Images:_** enthält das Bild des Grafiks

## 2) Request URL:  ```/graphics/search ```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/search`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
  0: [
      {
        additionalTextInformation: [],
        bibliography: "",
        catalogWorkReferences: [],
        classification: {classification: "", condition: "",…},
        conditionLevel: 0,
        dating: {dated: "1509", begin: 0000, end: 0000, remarks: "",…},
        description: "",
        dimensions: "",
        exhibitionHistory: "",
        id: "",
        images: {infos: {maxDimensions: {width: 0, height: 0}},…},
        inscription: "",
        inventoryNumber: ""
        involvedPersons: [{id: "", role: "Inventor", name: "", prefix: "", suffix: "",…}],
        involvedPersonsNames: [,…],
        isVirtual: false,
        keywords: [],
        langCode: "de",
        locations: [{type: "", term: "", path: "", url: ""},…],
        markings: "",
        medium: "",
        objectId: 000000,
        objectName: "",
        owner: "",
        provenance: "",
        publications: [{title: "", pageNumber: "", referenceId: ""}],
        references: {reprints: [{text: "", inventoryNumber: "", remark: ""}], relatedWorks: []},
        relatedWorks: "",
        repository: "",
        restorationSurveys: [{type: "", project: "", overallAnalysis: "", remarks: "",…}],
        signature: "",
        sortingNumber: "",
        structuredDimension: {element: "", width: "0.00", height: "00.00"},
        titles: [{type: "", title: "", remarks: ""}]
      }
    ],
  1: [...],
  2: [...]
}
```
Durch Eingabe in das Suchfeld gibt die Abfrage eine Liste von Grafiken über das eingegebene Detail zurück. Sie enthält eine Tabelle von Objekten, die die Details jedes Grafiks enthält. Detaillierte Informationen über die Antwort finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**



## 3) Request URL:  ```/graphics/getFilters ```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/getFilters`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
     artists: [
           "Lucas Cranach der Ältere",
           "Werkstatt Lucas Cranach der Ältere",
           "Lucas Cranach der Jüngere",
           "Werkstatt Lucas Cranach der Jüngere",
           "Anonymer Meister der Cranach-Werkstatt",
           "Hans Cranach",
           "Meister der Gregorsmesse",
           "Meister des Pflockschen Altars",
           "Simon Franck"
    ],

    classifications: [
           "Druckgrafik"
    ],

    locations: [
           "Wien",
           "Dresden",
           "Coburg",
           "Düsseldorf",
           "Eisenach",
           "Basel",
           "Braunschweig",
           "New York",
           "Weimar",
           "Amsterdam"
    ],

    mediumValues: [
           "Druck auf Papier",
           "Holzschnitt",
           "Holzschnitt und Typendruck",
           "Druck auf Vergépapier",
           "Holzschnitt, koloriert",
           "Druck auf Pergament",
           "Druck auf Velinpapier",
    ],

    owners: [
           "Albertina, Wien",
           "Germanisches Nationalmuseum, Nürnberg",
           "Österreichische Nationalbibliothek <Wien>",
           "Staatliche Kunstsammlungen Dresden",
           "Kunstsammlungen der Veste Coburg, Coburg",
           "Herzog Anton Ulrich-Museum, Braunschweig",
           "Kunstpalast",
           "Kupferstich-Kabinett, Staatliche Kunstsammlung, Dresden",
           "The Metropolitan Museum of Art, New York"
    ],

    repositories: [
           "Albertina, Wien",
           "Germanisches Nationalmuseum, Nürnberg",
           "Österreichische Nationalbibliothek <Wien>",
           "Staatliche Kunstsammlungen Dresden",
           "Kunstsammlungen der Veste Coburg, Coburg",
           "Herzog Anton Ulrich-Museum, Braunschweig",
           "Kunstpalast",
           "Kupferstich-Kabinett, Staatliche Kunstsammlung, Dresden",
           "The Metropolitan Museum of Art, New York"
    ]        

}
```
Wenn man auf das Symbol auf der rechten Seite der Navigationsleiste klickt, wird ein Suchfilter eingeblendet. Es enthält verschiedene Suchoptionen für die Benutzer. Die Antwort gibt eine Liste von Grafiken basierend auf den gewünschten Suchfiltern zurück. Detaillierte Informationen über die Abfrage finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**


## 4) Request URL:  ```/graphics/getGraphic ```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/getGraphic`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript
{
      additionalTextInformation: [],
      bibliography: "",
      catalogWorkReferences: [{description: "", referenceNumber: "", remarks: ""},…],
      classification: {classification: "", condition: "", printProcess: ""},
      conditionLevel: 0,
      dating: {dated: "", begin: 0000, end: 0000, remarks: "",…},
      description: "",
      dimensions: "",
      exhibitionHistory: "",
      images: {infos: {maxDimensions: {width: 0000, height: 0000}},…},
      inscription: "",
      inventoryNumber: "",
      involvedPersons: [{id: "", role: "", name: "", prefix: "", suffix: "",…}],
      involvedPersonsNames: [,…],
      isVirtual: false,
      keywords: [{type: "", term: "", path: "", url: ""},…],
      langCode: "de",
      locations: [{type: "", term: "", path: "", url: ""},…],
      markings: "",
      medium: "",
      objectId: 000000,
      objectName: "",
      owner: "",
      provenance: "",
      publications: [{title: "", pageNumber: "", referenceId: ""},…],
      references: {reprints: [{text: "", inventoryNumber: "", remark: ""}], relatedWorks: []},
      relatedWorks: "",
      repository: "",
      restorationSurveys: [{type: "", project: "", overallAnalysis: "", remarks: "",…}],
      signature: "",
      sortingNumber: "",
      structuredDimension: {element: "", width: "0.00", height: "00.00"},
      titles: [{type: "", title: "",…}]
}
```

Die folgende Abfrage enthält die Details zu einem einzelnen Grafiken. Detaillierte Informationen über die Abfrage finden Sie in der Dokumentation unter **[Datenstrukturen-der-CDA-API](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)**

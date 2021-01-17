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
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften:
* **_ID:_** ist die Elasticsearch-Dokument-ID
* **_Titles:_** enthält einen oder mehrere Titel
* **_Dating:_** 
* **_Images:_**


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
      exhibitionHistory: ""
      id: ""
      images: {infos: {maxDimensions: {width: 0000, height: 0000}},…}
      inscription: ""
      inventoryNumber: ""
      involvedPersons: [,…]
      involvedPersonsNames: [,…]
      isBestOf: false
      keywords: [{type: "", term: "",… }],
      langCode: "de",
      locations: [{type: "", term: "",…}],
      markings: "",
      medium: "Malerei auf Rotbuchenholz (Fagus sp.)↵↵[Kunsthistorisches Museum, revised 2011]",
      objectId: 000000,
      objectName: "",
      owner: "",
      provenance: "",
      publications: [{title: "", pageNumber: "", referenceId: ""}],
      references: [],
      relatedWorks: "",
      repository: "Kunsthistorisches Museum, Wien",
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
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)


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

}
```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)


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

}
```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)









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
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften:
* **_ID:_** ist die Elasticsearch-Dokument-ID
* **_Titles:_** enthält einen oder mehrere Titel
* **_Dating:_** 
* **_Images:_**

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
        locations: [{type: "Standort Cranach Objekt", term: "Braunschweig", path: "", url: ""},…],
        markings: "",
        medium: "",
        objectId: 934964,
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
        structuredDimension: {element: "", width: "0.00", height: "24.20"},
        titles: [{type: "", title: "", remarks: ""}]
      }
    ],
  1: [...],
  2: [...]
}
```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)


## 3) Request URL:  ```/graphics/getFilters ```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/getFilters`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript

```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)


## 4) Request URL:  ```/graphics/getGraphic ```
**_Method:_** `GET`

**_Example Request with Axios:_**
```javascript
axios.get(`http://localhost:9000/graphics/getGraphic`)
```
**_Example Response:_** <br>
**_Code:_** `200`

```javascript

```
Diese Abfrage gibt eine Liste von Bildern zurück, die nach ihrer Entstehungszeit gruppiert sind. Jedes Gemäldeobjekt enthält die folgenden Eigenschaften: Siehe Dokumentation [hier](https://github.com/ramichr/CRANACH/wiki/Datenstrukturen-der-CDA-API)

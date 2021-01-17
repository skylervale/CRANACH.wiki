## Paintings

Request URL:
```javascript
/paintings/timeline
```

Method:
`GET`

Example Request with Axios:
```javascript
axios.get(`http://localhost:9000/paintings/timeline`)
```
Example Response: <br>
Code: `200`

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
* ID: ist die Elasticsearch-Dokument-ID
* Titles: enthält einen oder mehrere Titel
* Dating: 
* Images:


## Graphics
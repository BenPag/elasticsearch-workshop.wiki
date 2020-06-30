# Aufgabe 1b -Elasticsearch Cheat Sheet
### JavaScript Objekte/Werte in JSON String konvertieren**
    
```js
const obj = {
    firstname: 'Max',
    lastName: 'Mustermann'
};
const string = JSON.stringify(obj);
// expected output: "{"firstname":"Max","lastName":"Mustermann"}"
```

Für mehr Informationen siehe [MDN JSON.stringify](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)

### Multi-document  APIs
```html
POST /_bulk
POST /<index>/_bulk
GET /_mget
GET /<index>/_mget
POST /<index>/_delete_by_quer
```
    
#### Beispiel
```html
POST /_bulk
{ "index" : { "_index" : "persons", "_id" : "1" } }
{ "firstname": "Max", "lastName": "Mustermann" }
{ "create": { "_index" : "persons", "_id" : "2" } }
{ "firstname": "Moritz", "lastName": "Mustermann" }

POST /persons/_bulk
{ "delete" : { "_id" : "2" } }
{ "update" : { "_id" : "1" } }
{ "doc" : { "firstname" : "Lukas" } }

GET /_mget
{
    "docs" : [
        {
            "_index" : "twitter",
            "_id" : "1"
        },
        {
            "_index" : "twitter",
            "_id" : "2"
        }
    ]
}
```

#### Hilfreiche Links
* [Elasticsearch: Bulk API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-bulk.html)
* [Elasticsearch: Mget API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-multi-get.html)

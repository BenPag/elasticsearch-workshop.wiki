# Aufgabe 1a -Elasticsearch Cheat Sheet

### Single document APIs
```http
POST /<index>/_doc
PUT /<index>/_doc/<_id>
```
#### Beispiel
```http
POST /foo/_doc
{
  "firstname": "Max",
  "lastName": "Mustermann"
}
```

### Index APIs 

    GET /<index_name>
    GET /foo

#### Hilfreiche Links
* [Elasticsearch: Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
* [Elasticsearch: Index API Example](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-index.html#getting-started-index)

# Elasticsearch Cheat Sheet
## Aufgabe 1a

**Single document APIs**

    POST /<index>/_doc
    PUT /<index>/_doc/<_id>

**Beispiel**
    
    POST /foo/_doc
    {
      "firstname": "Max",
      "lastName": "Mustermann"
    }

**Hilfreiche Links**
* [Elasticsearch: Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
* [Elasticsearch: Index API Example](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-index.html#getting-started-index)

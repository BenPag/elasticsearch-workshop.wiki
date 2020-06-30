
## Aufgabe 2 -Elasticsearch Cheat Sheet
### URI Suche mit Query-Parametern
* `q` enthält die Suchzeichenkette entsprechend der Query DSL
* `from` legt den Start-Offset der Dokumente fest (Standardwert: 0)
* `size` legt die Anzahl der zurückzugebenden Ergebnisse fest (Standardwert: 10)
* `sort` legt die Art der Sortierung fest
* `explain` gibt an, ob Details zur Berechnung des Scores angezeigt werden (Standardwert: false)

#### Beispiel: `match` query
```html
POST /paintings/_search
{
    "query": {
        "match": {
            "isBestOf": {
                "query": "true"
            }
        }
    }
}
```

#### Beispiel: `match_phrase` query
```html
POST /paintings/_search
{
    "query": {
        "match_phrase" : {
            "description" : {
                "query" : "Portrait"
            }
        }
    }
}
```

#### Hilfreiche Links
* [Elasticsearch: Getting Stared Search](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-search.html)
* [Elasticsearch: Request Body Parameters](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-body.html#search-request-body)
* [Elasticsearch: Volltextsuche](https://www.elastic.co/guide/en/elasticsearch/reference/current/full-text-queries.html#full-text-queries)
* [Elasticsearch: Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)
* [Elasticsearch: Bool Query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html)
* [Search API](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-search.html#search-search-api-example)

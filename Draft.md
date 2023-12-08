```javascript
SPARQL = QueryUnit / UpdateUnit
// [1]
QueryUnit = Query
// [2]
Query = p:Prologue WS* q:( SelectQuery / ConstructQuery / DescribeQuery / AskQuery ) v:ValuesClause
{
  let ast = { type: 'Query' };
  if (p.length) {
    ast.prologue = p;
  }
  ast.queryBody = q;
  if (v) {
    ast.values = v;
  }
  return ast;
}
// [3]
UpdateUnit = Update
// [4]
Prologue = ( BaseDecl / PrefixDecl )*
```

```sparql
SELECT * WHERE { ?s ?p ?o } LIMIT 10
```

```sparql
SELECT *
WHERE {
  ?s ?p ?o .
}
LIMIT 10
```

```json
{
  "@context": {
    "@vocab": "https://purl.org/sparql-formatter/ontology#",
    "type": "@type",
    "dataType": {
      "@type": "@id"
    }
  }
}
```

```json
{
  "type": "Query",
  "queryBody": {
    "select": [
      "*"
    ],
    "where": [
      {
        "type": "TriplesBlock",
        "triplePattern": [
          {
            "subject": {
              "variable": "s"
            },
            "properties": [
              {
                "predicate": {
                  "variable": "p"
                },
                "objects": [
                  {
                    "variable": "o"
                  }
                ]
              }
            ]
          }
        ]
      }
    ],
    "limitOffset": [
      {
        "limit": 10
      }
    ]
  }
}
```

```Turtle
@prefix : <https://purl.org/sparql-formatter/ontology#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

[] a :Query ;
   :queryBody [
       :select "*" ;
       :where [
           a :TriplesBlock ;
           :triplePattern [
               :subject [
                   :variable "s"
               ] ;
               :properties [
                   :predicate [
                       :variable "p"
                   ] ;
                   :objects [
                       :variable "o"
                   ]
               ]
           ]
       ] ;
       :limitOffset [
           :limit 10
       ]
   ] .
```

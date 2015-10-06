Currently, we are not able to merge/display knowledge bases like wikidata, YAGO or DBpedia in a proper way.

My Idea would be using a RDF like scheme, to convert results into a defined subset of the RDF data scheme, which could then parsed and displayed by searx. Because we have to display results in a quick manner, we are not able to iterate over the knowledge tree, so I think we have to build ourselve a database of values which are displayed by searx. (And which can also be translated later on)

## links:

http://www.w3.org/TR/rdf11-concepts/#section-Datatypes

https://en.wikipedia.org/wiki/YAGO_%28database%29

## basic structure

(Bottom up design)

### RDF to searx results (translation table)

we have to store a list of:
* known RDF keys
* the datatype of the key
* the name of the key, which could also be translated

```python
rdf_keys={'searx:title':{'datatype':'xsd:string', 'name':'Title'}
         ,'searx:developer':{'datatype':'xsd:string', 'name':'Developer'}
         ,'searx:date_of_birth':{'datatype':'xsd:date', 'name':'Born'}
         ,'searx:date_of_death':{'datatype':'xsd:date', 'name':'Died'}}
```

based on this translation table, we can merge results, and display key value pairs (and other informations) on the result page.

### RDF result from engine

the search engines returning results like the following style, which can be processed by searx. The translation table to display that informations are already designed in the example before.

```python
rdf_results=[{'searx:date_of_birth':{'values':['2015-10-05']}
             ,'searx:title':{'values':['this is some person']}}
            ,{'searx:date_of_birth':{'values':['2015-10-05']}
             ,'searx:name':{'values':['some persons name']}
             ,'searx:date_of_death':{'values':['2095-10-05']}}]
```

### Engine to RDF

we cannot tranlate key value pairs using long if else statements, so we should use a hashmap.

exampel for wikidata:
* we have to translate wikidata key to rdf key
* we have to translate datatypes (for example, string to date)

```python
wikidata_to_rdf={'P178':{'rdf':'searx:developer'}
                ,'P569':{'rdf':'searx:date_of_birth', 'format': string_to_date}
                ,'P570':{'rdf':'searx:date_of_death', 'format': string_to_date}}
```

## rdf documents:

* GEO: http://www.w3.org/2003/01/geo/wgs84_pos
* http://dublincore.org/documents/2012/06/14/dcmi-terms/
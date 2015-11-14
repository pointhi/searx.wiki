Currently, we are not able to merge/display knowledge bases like wikidata, YAGO or DBpedia in a proper way.

My Idea would be using a RDF like scheme, to convert results into a defined subset of the RDF data scheme, which could then parsed and displayed by searx. Because we have to display results in a quick manner, we are not able to iterate over a big knowledge tree, so I think we have to build ourselve a database of values which are displayed by searx. (And which can also be translated later on)

current progress of building a propper schema: [here](https://github.com/pointhi/searx/wiki/schema.org,-build-searx-specific-search-representation)

## links:

http://www.w3.org/TR/rdf11-concepts/#section-Datatypes

https://en.wikipedia.org/wiki/YAGO_%28database%29

http://semanticweb.org/wiki/Getting_data_from_the_Semantic_Web

https://tools.wmflabs.org/reasonator/

https://github.com/keleshev/schema

## graph libraries

http://igraph.org/python/doc/tutorial/tutorial.html
https://networkx.github.io/documentation/latest/tutorial/tutorial.html
http://graph-tool.skewed.de/

### minimal requirements:

* mergin of multible graphs with/without merging
* multigraph (it's possible to have multible edges with different attributes but same nodes)
* edges with attributes

### ideas for realisation:

* every result is a graph node which can be used by a real result, which means we duplicate every result node for the use of traceability. So we need different types of edges:
 * attribute edge (a image is for example a edge from a website to an ImageObject)
 * result edge (every result is based on one or multible results)
 * relation edge (representing how related two edges probably are, important for possible merges, result visualisation)

## basic structure (schema.org)

structure based on http://schema.org

possible schema defined [on this wiki page](https://github.com/pointhi/searx/wiki/schema.org,-build-searx-specific-search-representation)

### schema.org representation inside searx

we have to store a list of:
* known schema.org types
* known schema.org keys
* the datatype of the keys
* the name of the key, which could also be translated

```python
type_tree={'Thing' # root element
          ,'CreativeWork':'Thing'
          ,'WebSite,':'CreativeWork'
          ,'MediaObject':'CreativeWork'
          ,'ImageObject':'MediaObject'
          ,'VideoObject':'MediaObject'
          ,'AudioObject':'MediaObject'
          ,'SoftwareSourceCode':'CreativeWork'
          ,'GeoCoordinates':'Thing'
          ,'ContactPoint':'Thing'
          ,'PostalAddress':'ContactPoint'
          ,'Place':'Thing'
          ,'Organization':'Thing'
          ,'LocalBusiness':{'Place','Organization'} # a LocalBusiness is a Place as well as a Organization
          }

propertys={'description':{'type':'Thing', 'primitive_datatype':'string', 'name':'description'}
          ,'image':{'type':'Thing', 'datatype':'ImageObject'}
          ,'name':{'type':'Thing', 'primitive_datatype':'string', 'name':'name'}
          ,'url':{'type':'Thing', 'primitive_datatype':'url', 'name':'url'}
          ,'audio':{'type':'CreativeWork', 'datatype':'AudioObject'}
          ,'author':{'type':'CreativeWork', 'datatype':'author', 'name':'author'}
          ,'dateCreated':{'type':'CreativeWork', 'primitive_datatype':'date', 'name':'creation date'}
          }
```

furthermore, we can create some lookup tables, to speedup search:

```python
parent_types_lookup={'Thing':{} # root element
                    ,'CreativeWork':{'Thing'}
                    ,'WebSite':{'CreativeWork','Thing'}
                    ,'MediaObject':{'CreativeWork','Thing'}
                    ,'ImageObject':{'MediaObject','CreativeWork','Thing'}
                    ,'VideoObject':{'MediaObject','CreativeWork','Thing'}
                    } #...

propertys_lookup={'Thing':{'description','image','name','url'}
                 ,'CreativeWork':{'audio','author','dateCreated'}
                 } #...
```


based on this translation tables, we can merge results, and display key value pairs (and other informations) on the result page.

### representation of results

results are normaly graphs, which can be connected rather freely. I think using an uuid for every graph node as reference would be the best sollution (and adding a lookup table which shows what graph node is referencing to this node)

```python
results={'a959977':{'@type':'WebSite'
                   ,'headline': 'some search result'
                   ,'description':'this is some description'
                   ,'image':Node('66a70c6') # reference to image node
                   ,'inLanguage':'de_DE'
                   ,'url':'http://example.org'
                   }
        ,'d2fd566':{'@type':'WebSite'
                   ,'headline': 'some other search result'
                   ,'description':'this is some other description'
                   ,'inLanguage':'en_US'
                   ,'url':'http://new-example.org'
                   }
        ,'66a70c6':{'@type':'ImageObject'
                   ,'contentUrl':'http://example.org/image.jpg'
                   ,'url':'http://example.org'
                   }
        } #...
```

we also need a lookup table, to allow quick merging of results.

```python
results_connection_lookup={'a959977':{}
                          ,'d2fd566':{}
                          ,'66a70c6':{'a959977'}
                          } #...
```

TODO: probably using a ```@parent``` tag instead of lookup table?

### Engine to schema.org

we should not parse key value pairs using long if else statements, so we could instead use a table which defines what key is related in what way to the schema.

#### example for wikidata:
* we have to translate wikidata key to schema.org keys
* we have to translate datatypes (for example, string to date)
* we have to find relations (Person which developed a CreativeWork)

```python
wikidata_to_rdf={'P178':{'key':'creator', 'type':'SoftwareApplication', 'key_type':['Person', 'Organisation']}
                ,'P569':{'key':'birthDate', 'type':'Person', 'format': string_to_date}
                ,'P570':{'key':'deathDate', 'type':'Person', 'format': string_to_date}}
```

##### more detailed

```python
'P178':{'key':'creator', 'type':'SoftwareApplication', 'key_type':['Person', 'Organisation']}
```

```P178 (developer)``` (Wikidata entity) is the ```creator``` of a ```SoftwareApplication``` which can be either a ```Person``` or an ```Organisation```

### representation for the search engine

TODO: probably using arrays ?
TODO: probably using graph for representation (because multible results could point to the same entity), otherwise it would be to complex yet

```python
results={'@type':'WebSite'
        ,'headline': 'some search result'
        ,'description':'this is some description'
        ,'inLanguage':'de_DE'
        ,'url':'http://example.org'
        ,'image': {'@type':'ImageObject'
                  ,'contentUrl':'http://example.org/image.jpg'
                  ,'url':'http://example.org'
                  ,'thumbnail': {'@type':'ImageObject'
                                ,'contentUrl':'http://example.org/image_small.jpg'
                                }
                  }
        }
```
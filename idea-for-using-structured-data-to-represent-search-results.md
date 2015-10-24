Currently, we are not able to merge/display knowledge bases like wikidata, YAGO or DBpedia in a proper way.

My Idea would be using a RDF like scheme, to convert results into a defined subset of the RDF data scheme, which could then parsed and displayed by searx. Because we have to display results in a quick manner, we are not able to iterate over the knowledge tree, so I think we have to build ourselve a database of values which are displayed by searx. (And which can also be translated later on)

current progress of building a schema: [here](https://github.com/pointhi/searx/wiki/schema.org,-build-searx-specific-search-representation)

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
rdf_results=[{'searx:date_of_birth':['2015-10-05']
             ,'searx:title':['this is some person']}
            ,{'searx:date_of_birth':['2015-10-05']
             ,'searx:name':['some persons name']
             ,'searx:date_of_death':['2095-10-05']}]
```

### Engine to RDF

we should not parse key value pairs using long if else statements, so we could instead use a hashmap.

exampel for wikidata:
* we have to translate wikidata key to rdf key
* we have to translate datatypes (for example, string to date)

```python
wikidata_to_rdf={'P178':{'rdf':'searx:developer'}
                ,'P569':{'rdf':'searx:date_of_birth', 'format': string_to_date}
                ,'P570':{'rdf':'searx:date_of_death', 'format': string_to_date}}
```

## schema.org

http://schema.org

#### Thing

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| description          | Text          | A short description of the item.                    |
| image                | ImageObject   | An image of the item.                               |
| sameAs               | URL           | URL of a reference Web page                         |
| url                  | URL           | URL of the item.                                    |
| name                 | Text          | The name of the item.                               |
| alternateName        | Text          | An alias for the item.                              |

#### ImageObject 

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| representativeOfPage | Boolean       | Image is representative of the content of the page. |
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |
| contentUrl           | URL           | Actual bytes of the media object                    |
| height               | int (todo)    | The height of the item.                             |
| width                | int (todo)    | The width of the item.                              |

### Example

http://schema.org/WebSite

First examples

TODO: probably using arrays ?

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

## rdf data model

#### general

based on: http://dublincore.org/documents/2012/06/14/dcmi-terms

|     RDF Node      | Datatype  |                Information               |
|-------------------|-----------|------------------------------------------|
| dc:title          | string    | A name given to the resource             |
| dc:description    | string    | An account of the resource               |
| dc:language       | string    | A language of the resource               |
| dc:creator        | string    | An entity primarily responsible for making the resource | 
| dc:publisher      | string    | An entity responsible for making the resource available |
| dc:relation       | string    | A related resource                       |
| dc:source         | string    | A related resource from which the described resource is derived |
| dc:subject        | ?         | The topic of the resource                |
| dc:type           | ?         | The nature or genre of the resource      |
| dc:abstract       | string    | A summary of the resource.               |

#### geodata

based on: http://www.w3.org/2003/01/geo/wgs84_pos

|     RDF Node      | Datatype  |                Information               |
|-------------------|-----------|------------------------------------------|
| geo:lat           | double    | The WGS84 latitude of a SpatialThing     |
| geo:long          | double    | The WGS84 longitude of a SpatialThing    |
| geo:alt           | double    | The WGS84 altitude of a SpatialThing     |

own design (probably there is an official one which we can use)

|     RDF Node      | Datatype  |                Information               |
|-------------------|-----------|------------------------------------------|
| osm:node          | long      | ID of the OSM Node                       |
| osm:way           | long      | ID of the OSM Way                        |
| osm:relation      | long      | ID of the OSM Relation                   |
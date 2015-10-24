Hy, I would try to define a schema based on a subset of schema.org and own definitions(if nothing useful is already available), which could be used to represent search-results for searx.

This should be a list of Propertys, without double occupancy (To simplify the code). It is not required that the Property is displayed or used for ranking. (But could be used in the future)

## Main Types

Required to represent basic informations as already done in searx

### [@type=Thing](https://schema.org/Thing)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| description          | Text          | A short description of the item.                    |
| image                | ImageObject   | An image of the item.                               |
| url                  | URL           | URL of the item.                                    |

### [@type=CreativeWork](https://schema.org/CreativeWork), based on Thing

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| alternativeHeadline  | Text          | A secondary title of the CreativeWork.              |
| audio                | AudioObject   | An embedded audio object.                           |
| author               | Person        | The author of this content.                         | 
| dateCreated          | Date          | The date on which the CreativeWork was created.     |
| dateModified         | Date          | The date on which the CreativeWork was most recently modified. |
| datePublished        | Date          | Date of first broadcast/publication.                |
| headline             | Text          | Headline of the article.                            |
| inLanguage           | Language      | The language of the content or performance or used in an action. |
| isFamilyFriendly     | Boolean       | Indicates whether this content is family friendly.  |
| keywords             | Text          | Keywords or tags used to describe this content.     |
| license              | URL           | A license document that applies to this content     |
| text                 | Text          | The textual content of this CreativeWork.           |
| typicalAgeRange      | Text          | The typical expected age range, e.g. '7-9', '11-'.  |
| video                | VideoObject   | An embedded video object.                           |

### [@type=WebSite](https://schema.org/WebSite), based on CreativeWork

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### [@type=MediaObject](https://schema.org/MediaObject), based on CreativeWork

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| contentUrl           | URL           | Actual bytes of the media object                    |
| height               | int (todo)    | The height of the item.                             |
| width                | int (todo)    | The width of the item.                              |

### [@type=ImageObject](https://schema.org/ImageObject), based on MediaObject

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| representativeOfPage | Boolean       | Image is representative of the content of the page. |
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |

### [@type=VideoObject](https://schema.org/VideoObject), based on MediaObject
|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |

### [@type=AudioObject](https://schema.org/AudioObject), based on MediaObject

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### [@type=SoftwareSourceCode](https://schema.org/SoftwareSourceCode), based on CreativeWork

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| codeRepository       | URL           | Link to the repository where the un-compiled, human readable code and related code is located (SVN, github, CodePlex). |
| programmingLanguage  | Language      | The computer programming language.                  |

### [@type=GeoCoordinates](https://schema.org/GeoCoordinates), based on Thing

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| elevation            | Number        | The elevation of a location.                        |
| latitude             | Number        | The latitude of a location.                         |
| longitude            | Number        | The longitude of a location.                        |

### [@type=ContactPoint](https://schema.org/ContactPoint), based on Thing

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### [@type=PostalAddress](https://schema.org/PostalAddress), based on ContactPoint

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| addressCountry       | Text (not conform) | The country as  ISO 3166-1 alpha-2 country code. |
| addressLocality      | Text          | The locality. For example, Mountain View.           |
| addressRegion        | Text          | The region. For example, CA.                        |
| postalCode           | Text          | The postal code. For example, 94043.                |
| streetAddress        | Text          | The street address. For example, 1600 Amphitheatre Pkwy. |

### [@type=Place](https://schema.org/Place), based on Thing

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| address              | PostalAddress | Physical address of the item.                       |
| geo                  | GeoCoordinates or *GeoShape * | The geo coordinates of the place.   |
| containedIn          | Place         | The basic containment relation between places.      |
| faxNumber            | Text          | The fax number.                                     |
| logo                 | ImageObject   | An associated logo.                                 |
| photo                | ImageObject   | A photograph of this place.                         |
| telephone            | Text          | The telephone .                                     |

## Special Types

Nice to have, ca be extended to display special results

### Person: [@type=Person](https://schema.org/Person)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### Organization: [@type=Organization](https://schema.org/Organization)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### Event: [@type=Event](https://schema.org/Event)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
Hy, I would try to define a schema based on a subset of schema.org and own definitions(if nothing useful is already available), which could be used to represent search-results for searx.

This should be a list of Propertys, without double occupancy (To simplify the code). It is not required that the Property is displayed or used for ranking. (But could be used in the future)

## Main Types

Required to represent basic informations as already done in searx

### Website: [@type=WebSite](https://schema.org/WebSite)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| alternativeHeadline  | Text          | A secondary title of the CreativeWork.              |
| audio                | AudioObject   | An embedded audio object.                           |
| author               | Person        | The author of this content.                         | 
| dateCreated          | Date          | The date on which the CreativeWork was created.     |
| dateModified         | Date          | The date on which the CreativeWork was most recently modified. |
| datePublished        | Date          | Date of first broadcast/publication.                |
| **description**      | Text          | A short description of the item.                    |
| **headline**         | Text          | Headline of the article.                            |
| **inLanguage**       | Language      | The language of the content or performance or used in an action. |
| image                | ImageObject   | An image of the item.                               |
| isFamilyFriendly     | Boolean       | Indicates whether this content is family friendly.  |
| keywords             | Text          | Keywords or tags used to describe this content.     |
| license              | URL           | A license document that applies to this content     |
| text                 | Text          | The textual content of this CreativeWork.           |
| typicalAgeRange      | Text          | The typical expected age range, e.g. '7-9', '11-'.  |
| **url**              | URL           | URL of the item.                                    |
| video                | VideoObject   | An embedded video object.                           |

TODO: sameAs?

### Image: [@type=ImageObject](https://schema.org/ImageObject)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| contentUrl           | URL           | Actual bytes of the media object                    |
| description          | Text          | A short description of the item.                    |
| headline             | Text          | Headline of the article.                            |
| height               | int (todo)    | The height of the item.                             |
| inLanguage           | Language      | The language of the content or performance or used in an action. |
| isFamilyFriendly     | Boolean       | Indicates whether this content is family friendly.  |
| license              | URL           | A license document that applies to this content     |
| keywords             | Text          | Keywords or tags used to describe this content.     |
| representativeOfPage | Boolean       | Image is representative of the content of the page. |
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |
| typicalAgeRange      | Text          | The typical expected age range, e.g. '7-9', '11-'.  |
| url                  | URL           | URL of the item.                                    |
| width                | int (todo)    | The width of the item.                              |

### Video: [@type=VideoObject](https://schema.org/VideoObject)
|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| contentUrl           | URL           | Actual bytes of the media object                    |
| description          | Text          | A short description of the item.                    |
| headline             | Text          | Headline of the article.                            |
| height               | int (todo)    | The height of the item.                             |
| inLanguage           | Language      | The language of the content or performance or used in an action. |
| isFamilyFriendly     | Boolean       | Indicates whether this content is family friendly.  |
| license              | URL           | A license document that applies to this content     |
| keywords             | Text          | Keywords or tags used to describe this content.     |
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |
| typicalAgeRange      | Text          | The typical expected age range, e.g. '7-9', '11-'.  |
| url                  | URL           | URL of the item.                                    |
| width                | int (todo)    | The width of the item.                              |

### Audio: [@type=AudioObject](https://schema.org/AudioObject)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### Source Code: [@type=SoftwareSourceCode](https://schema.org/SoftwareSourceCode)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### Geographic: [@type=Place](https://schema.org/Place)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### NewsArticle: [@type=NewsArticle](https://schema.org/NewsArticle)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

useful?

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
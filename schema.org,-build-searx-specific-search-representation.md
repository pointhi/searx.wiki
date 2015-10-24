Hy, I would try to define a schema based on a subset of schema.org and own definitions(if nothing useful is already available), which could be used to represent search-results for searx.

## Main Types

Required to represent basic informations as already done in searx

### Website: [@type=WebSite](https://schema.org/WebSite)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|

### Image: [@type=ImageObject](https://schema.org/ImageObject)

|     Property         | Expected Type |                Description                          |
|----------------------|---------------|-----------------------------------------------------|
| representativeOfPage | Boolean       | Image is representative of the content of the page. |
| thumbnail            | ImageObject   | Thumbnail image for an image or video.              |
| contentUrl           | URL           | Actual bytes of the media object                    |
| height               | int (todo)    | The height of the item.                             |
| width                | int (todo)    | The width of the item.                              |

### Video: [@type=VideoObject](https://schema.org/VideoObject)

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
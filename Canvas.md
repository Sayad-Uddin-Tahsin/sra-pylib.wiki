[//]: Filter_Main
# _class_ **Filter**
The Main Class of Canvas/Filter.

## <code>**Blue**(_avatar_url: str, name: str = "image.png"_)</code>
Blueify your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the gif was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Filter class
filters = canvas.Filter()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Blue(avatar_url)
```
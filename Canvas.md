The Canvas Category of this library provides various image manipulation features such as overlays, filters, and memes. With the Canvas Category, you can easily create customized images by providing inputs such as image URLs, text, and colors. Whether you want to add a Wasted overlay to an avatar or generate a meme with custom text, the Canvas Category has got you covered.

[//]: Filter_Main
# _class_ **Filter**
The Main Class of Canvas/Filter.

[//]: Blue
## <code>**Blue**(_avatar_url: str, name: str = "image.png"_)</code>
Blueify your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

[//]: Blue
## <code>**Blurple**(_avatar_url: str, name: str = "image.png"_)</code>
Blurplify your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Blurple(avatar_url)
```

[//]: Blurple2
## <code>**Blurple2**(_avatar_url: str, name: str = "image.png"_)</code>
Blurplify your Avatar (New Discord blurple).

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Blurple2(avatar_url)
```

[//]: Brightness
## <code>**Brightness**(_avatar_url: str, brightness: int = 30, name: str = "image.png"_)</code>
Brighten your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **brightness** (int, optional): The Brightness Power (Format must be within `0 - 255`). Defaults to "30".
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [InvalidBrightnessPower](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidbrightnesspower): Raised when the Brightness is not within `0 - 255`.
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
filters.Brightness(avatar_url)
```

[//]: Tint
## <code>**Tint**(_avatar_url: str, color: str, name: str = "image.png"_)</code>
Tint your Avatar a certain color.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **color** (str): The Color Code in HEX without #
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [InvalidHEXColor](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidhexcolor): Raised when the HEX Color given, is invalid.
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
filters.Tint(avatar_url, color="d44242")
```

[//]: Color
## <code>**Color**(_avatar_url: str, color: str, name: str = "image.png"_)</code>
Tint your Avatar a certain color. An alias of [Tint](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Canvas#tintavatar_url-str-color-str-name-str--imagepng)

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **color** (str): The Color Code in HEX without #
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [InvalidHEXColor](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidhexcolor): Raised when the HEX Color given, is invalid.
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
filters.Color(avatar_url, color="d44242")
```

[//]: Green
## <code>**Green**(_avatar_url: str, name: str = "image.png"_)</code>
Make your Avatar green like the Hulk.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Green(avatar_url)
```

[//]: Greyscale
## <code>**Greyscale**(_avatar_url: str, name: str = "image.png"_)</code>
Greyscale your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Greyscale(avatar_url)
```

[//]: InvertGrayscale
## <code>**InvertGrayscale**(_avatar_url: str, name: str = "image.png"_)</code>
Invert and grayscale your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.InvertGrayscale(avatar_url)
```

[//]: Red
## <code>**Red**(_avatar_url: str, name: str = "image.png"_)</code>
Redify your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Red(avatar_url)
```

[//]: Sepia
## <code>**Sepia**(_avatar_url: str, name: str = "image.png"_)</code>
Apply a sepia filter to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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
filters.Sepia(avatar_url)
```

[//]: Threshold
## <code>**Threshold**(_avatar_url: str, threshold: int = 100, name: str = "image.png"_)</code>
Threshold your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **threshold** (int, optional): Threshold Power. Defaults to "100".
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [ThresholdError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#thresholderror): Raised when the Threshold Power is not within `0 - 255`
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
filters.Threshold(avatar_url, threshold=150)
```

[//]: Misc_Main
# _class_ **Misc**
The Main Class of Canvas/Misc.

[//]: BisexualBorder
## <code>**BisexualBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Add a bisex flag border to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.BisexualBorder(avatar_url)
```

[//]: Blur
## <code>**Blur**(_avatar_url: str, name: str = "image.png"_)</code>
Blur your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Blur(avatar_url)
```

[//]: CircleCrop
## <code>**CircleCrop**(_avatar_url: str, name: str = "image.png"_)</code>
Crop an image to a Circle.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.CircleCrop(avatar_url)
```

[//]: ColorViewer
## <code>**ColorViewer**(hex: str, name: str = "image.png"_)</code>
View a color.

#### Parameters

- **hex** (str): The Color Code in HEX without #
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidHEXColor](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidhexcolor): Raised when the HEX color code given, is invalid
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get and save the image
filters.ColorViewer(avatar_url)
```

[//]: HeartCrop
## <code>**HeartCrop**(_avatar_url: str, name: str = "image.png"_)</code>
Crop an image to a heart shape.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.HeartCrop(avatar_url)
```

[//]: RGBtoHEX
## <code>**RGBtoHEX**(_rgb: str_)</code>
Blur your Avatar.

#### Parameters

- **rgb** (str): RGB Color Code

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: HEX Color Code

#### Exceptions

- [InvalidRGBCode](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidrgbcode): Raised when the RGB Code given is invalid
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get and save the image
filters.RGBtoHEX("0, 0, 50")
```

[//]: Horny
## <code>**Blur**(_avatar_url: str, name: str = "image.png"_)</code>
Makes Horny card with the Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Horny(avatar_url)
```

[//]: ItsSoStupid
## <code>**ItsSoStupid**(_avatar_url: str, name: str = "image.png"_)</code>
Make an "Its so stupid" meme with your Avatar

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.ItsSoStupid(avatar_url)
```

[//]: Jpg
## <code>**Jpg**(_avatar_url: str, name: str = "image.png"_)</code>
Blur your Avatar. An alias of [Blur](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Canvas#bluravatar_url-str-name-str--imagepng)

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Jpg(avatar_url)
```

[//]: LesbianBorder
## <code>**LesbianBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Add a lesbian flag border to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.LesbianBorder(avatar_url)
```

[//]: LGBTBorder
## <code>**LGBTBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Add a lgbt flag border to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.LGBTBorder(avatar_url)
```

[//]: Lolice
## <code>**Lolice**(_avatar_url: str, name: str = "image.png"_)</code>
Make Loli police to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Lolice(avatar_url)
```

[//]: GenshinNamecard
## <code>**GenshinNamecard**(_avatar_url: str, username: str, birthday: str, description: str = None, name: str = "image.png"_)</code>
Make Genshin Namecard

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **username** (str): A Username
- **birthday** (str): A Birthday
- **description** (str, optional): A description for the Card. Defaults to "(No Signature)"
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.GenshinNamecard(avatar_url=avatar_url, username="Tahsin", birthday="1/1/2000")
```

[//]: NoBitches
## <code>**NoBitches**(_text: str, name: str = "image.png"_)</code>
Make No Bitches Meme.

#### Parameters

- **text** (str): Text
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get and save the image
filters.NoBitches(text="Hello")
```

[//]: NonbinaryBorder
## <code>**NonbinaryBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Make Nonbinary Bordered Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.NonbinaryBorder(avatar_url)
```

[//]: Oogway
## <code>**Oogway**(_quote: str, name: str = "image.png"_)</code>
Make Oogway meme with custom quote.

#### Parameters

- **quote** (str): The Custom Quote
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get and save the image
filters.Oogway(quote="sra is poggers")
```

[//]: Oogway2
## <code>**Oogway2**(_quote: str, name: str = "image.png"_)</code>
Make Oogway meme with custom quote. (Updated)

#### Parameters

- **quote** (str): The Custom Quote
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get and save the image
filters.Oogway2(quote="sra is poggers")
```

[//]: PansexualBorder
## <code>**PansexualBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Make Pansexual Bordered Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.PansexualBorder(avatar_url)
```

[//]: Pixelate
## <code>**Pixelate**(_avatar_url: str, name: str = "image.png"_)</code>
Make your Pixelated Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Pixelate(avatar_url)
```

[//]: HEXtoRGB
## <code>**HEXtoRGB**(_hex: str_)</code>
Converts HEX code to RGB code.

#### Parameters
- **hex** (str): the HEX Code

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: RGB Code

#### Exceptions
- [InvalidHEXColor](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidhexcolor): Raised when HEX color code given, is invalid.
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Misc class
filters = canvas.Misc()

# Get the RGB Code
filters.HEXtoRGB("000032")
```

[//]: SimpCard
## <code>**SimpCard**(_avatar_url: str, name: str = "image.png"_)</code>
Make Simp Card with your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.SimpCard(avatar_url)
```

[//]: Tonikawa
## <code>**Tonikawa**(_avatar_url: str, name: str = "image.png"_)</code>
Make Tonikawa with your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Tonikawa(avatar_url)
```

[//]: TransgenderBorder
## <code>**TransgenderBorder**(_avatar_url: str, name: str = "image.png"_)</code>
Make Transgender Border with your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.TransgenderBorder(avatar_url)
```

[//]: Tweet
## <code>**Tweet**(_display_name: str, username: str, avatar_url: str, comment: str, replyNumber: int = None, likeNumber: int = None, retweetNumber: int = None, theme: str = 'light', name: str = "image.png"_)</code>
Blur your Avatar.

#### Parameters

- **display_name** (str): A Username for the Tweet.
- **username** (str): A Username for the Tweet.
- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **comment** (str): The Comment.
- **replyNumber** (int, optional): Number of Replies.
- **likeNumber** (int, optional): Number of Likes.
- **retweetNumber** (int, optional): Number of retweets.
- **theme** (str, optional): Tweeter Theme. Defaults to "light".
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [DisplayNameError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#displaynameerror): Raised when the Display Name doesn't meet the conditions
- [UsernameError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#usernameerror): Raised when the Username doesn't meet the conditions
- [CommentError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#commenterror): Raised when the Comment doesn't meet the conditions
- [ThemeError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#themeerror): Raised when the Theme is Invalid
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Tweet(display_name="Tahsin", username="Tahsin#0242", avatar_url=avatar_url, comment="Look, I'm using the sra-pylib Library!!!")
```

[//]: YoutubeComment
## <code>**YoutubeComment**(_username: str, avatar_url: str, comment: str, name: str = "image.png"_)</code>
Make Fake Youtube Comment.

#### Parameters

- **username** (str): A Username for the Comment
- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **comment** (str): The Comment
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Misc class
filters = canvas.Misc()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.YoutubeComment(username="Tahsin", avatar_url=avatar_url, comment="sra-pylib is Awesome!!!")
```

[//]: Overlay_Main
# _class_ **Overlay**
The Main Class of Canvas/Overlay.


[//]: Comrade
## <code>**Comrade**(_avatar_url: str, name: str = "image.png"_)</code>
Make Comraded Avatar

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Comrade(avatar_url)
```

[//]: Gay
## <code>**Gay**(_avatar_url: str, name: str = "image.png"_)</code>
Give your Avatar a rainbow overlay.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Gay(avatar_url)
```

[//]: Glass
## <code>**Glass**(_avatar_url: str, name: str = "image.png"_)</code>
Give your Avatar a glass effect overlay

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Glass(avatar_url)
```

[//]: Jail
## <code>**Jail**(_avatar_url: str, name: str = "image.png"_)</code>
Make your Avatar Jailed

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Jail(avatar_url)
```

[//]: Passed
## <code>**Passed**(_avatar_url: str, name: str = "image.png"_)</code>
Mission passed overlay to your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Passed(avatar_url)
```

[//]: Triggered
## <code>**Triggered**(_avatar_url: str, name: str = "image.gif"_)</code>
Get a Triggered GIF with your Avatar.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.gif`.
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import canvas

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Triggered(avatar_url)
```

[//]: Wasted
## <code>**Wasted**(_avatar_url: str, name: str = "image.png"_)</code>
Give your Avatar a Wasted overlay.

#### Parameters

- **avatar_url** (str): Avatar URL (Format must be `.jpg` or `.png`).
- **name** (str, optional): Image name/path. Defaults to "image.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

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

# Create a new instance of the Overlay class
filters = canvas.Overlay()

# Discord Avatar
avatar_url = "https://res.cloudinary.com/dvx7o1atn/image/upload/v1680858950/Tahsin_AVATR_astronaut_yannbh.png"

# Get and save the image
filters.Wasted(avatar_url)
```
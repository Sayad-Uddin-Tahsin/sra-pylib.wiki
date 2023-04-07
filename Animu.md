The Animu category is a collection of endpoints provided by the Some Random API that returns various anime-related GIFs. These endpoints can be used by developers to integrate anime-related features into their applications or projects.

[//]: FacePalm
## _class_ **FacePalm**
Returns the GIF Link of a Face Palm

#### Attributes
- **gif_link** (str): The gif link of face palm.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_gif**(_name: str = "face palm.gif"_)</code>
Saves the face palm gif.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "face palm.gif".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the gif was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given rather than `.gif`.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.

### Example
```py
from sra import animu

# Create a new instance of the Face Palm class
facepalm = animu.FacePalm()

# Get the gif link of the face palm
gif_link = facepalm.gif_link

# Save the pace palm gif
facepalm.save_gif("face_palm.gif")
```

[//]: Hug
## _class_ **Hug**
Returns the GIF Link of a Hug

#### Attributes
- **gif_link** (str): The gif link of hug.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_gif**(_name: str = "hug.gif"_)</code>
Saves the hug gif.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "hug.gif".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the gif was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given rather than `.gif`.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.

### Example
```py
from sra import animu

# Create a new instance of the Hug class
hug = animu.Hug()

# Get the gif link of the hug
gif_link = hug.gif_link

# Save the hug gif
hug.save_gif("hug.gif")
```

[//]: Pat
## _class_ **Pat**
Returns the GIF Link of a Pat

#### Attributes
- **gif_link** (str): The gif link of pat.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_gif**(_name: str = "pat.gif"_)</code>
Saves the pat gif.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "pat.gif".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the gif was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given rather than `.gif`.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.

### Example
```py
from sra import animu

# Create a new instance of the Pat class
pat = animu.Pat()

# Get the gif link of the face palm
gif_link = pat.gif_link

# Save the pat gif
pat.save_gif("pat.gif")
```

[//]: Wink
## _class_ **Wink**
Returns the GIF Link of a Wink

#### Attributes
- **gif_link** (str): The gif link of wink.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_gif**(_name: str = "wink.gif"_)</code>
Saves the wink gif.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "wink.gif".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the gif was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given rather than `.gif`.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the gif fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the gif fails to save.

### Example
```py
from sra import animu

# Create a new instance of the Wink class
wink = animu.Wink()

# Get the gif link of the wink
gif_link = wink.gif_link

# Save the wink gif
wink.save_gif("wink.gif")
```

[//]: Quote
## _class_ **Quote**
Returns a random Quote from Anime

#### Attributes
- **quote** (str): The Quote sentence
- **character** (str): The Character it given
- **anime_name** (str): The Anime name from where the Quote from
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**structured**()</code>
Returns a random Quote in a structured Way.

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Returns the Quote, Character and Anime Name structurally.

### Example
```py
from sra import animu

# Create a new instance of the Quote class
quote = animu.Quote()

# Get the quote sentence, character, anime name of the quote
sentence = quote.quote
character = quote.character
anime = quote.anime

# Get the Structured Quote
structured = quote.structured()
```
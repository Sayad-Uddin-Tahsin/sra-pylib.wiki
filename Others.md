The Others category provides a range of miscellaneous functionalities such as encoding and decoding of Base64 and Binary formats. It also allows users to access a vast collection of jokes and lyrics, as well as look up the definitions of words.


[//]: Base64_Main
# _class_ **Base64**
The Main Class of Base64

[//]: Encode
## <code>**encode**(_text: str_)</code>
Encode a Text to Base64 code

#### Parameters

- **text** (str): The Human Readable text

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Base64 Encoded text

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Base64 class
base64 = others.Base64()

# Get the Encoded Text
encoded = base64.encode("Look, it can encode to Base64")
```

[//]: Decode
## <code>**decode**(_base64: str_)</code>
Decode a Base64 code to Human Readable Text

#### Parameters

- **base64** (str): The Base64 code

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Human Readable Text

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Base64 class
base64 = others.Base64()

# Get the Decoded Human Readable Text
decoded = base64.decode("TG9vaywgaXQgY2FuIGRlY29kZSB0byBIdW1hbiBSZWFkYWJsZSBUZXh0")
```

[//]: Binary_Main
# _class_ **Binary**
The Main Class of Binary

[//]: Encode
## <code>**encode**(_text: str_)</code>
Encode a Text to Binary code

#### Parameters

- **text** (str): The Human Readable text

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Binary code

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Base64 class
binary = others.Binary()

# Get the Encoded Text
encoded = binary.encode("Look, it can encode to Binary")
```

[//]: Decode
## <code>**decode**(_binary: str_)</code>
Decode a Binary code to Human Readable Text

#### Parameters

- **base64** (str): The Binary code

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Human Readable Text

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Binary class
binary = others.Binary()

# Get the Decoded Text
decoded = binary.decode("01101100011011110110111101101011001011000010000001101001011101000010000001100011011000010110111000100000011001000110010101100011011011110110010001100101001000000110011001110010011011110110110100100000011000100110100101101110011000010111001001111001")
```

## _class_ **BotToken**
Generates Fake Discord Bot Token

#### Parameters
- **id** (str, optional): The Bot Token

#### Attributes
- **token** (str): The bot TOKEN.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the BotToken class
btoken = others.BotToken("12345678912345678")

# Get the token
token = btoken.token
```

## _class_ **Dictionary**
Get the Definition of any Word!

#### Parameters
- **word** (str): The ward to search for

#### Attributes
- **definition** (str): The definition of the word
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Disctionary class
dictionary = others.Dictionary("Hello")

# Get the token
definition = dictionary.definition
```

## _class_ **Joke**
Get a random Jokes

#### Attributes
- **joke** (str): The Joke
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Joke class
jokes = others.Joke()

# Get the Joke
joke = jokes.joke
```


## _class_ **Lyrics**
Get Lyrics by Name

#### Parameters
- **name** (str): The song name to search lyrics for

#### Attributes
- **title** (str): The song Title
- **author** (str): The song Author
- **lyrics** (str): The song Lyrics
- **thumbnail** (str): The song Thumbnail
- **link** (str): The song Link
- **disclaimer ** (str): The song Disclaimer
- **structured** (str): The song in a structured way contains all the attributes
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import others

# Create a new instance of the Lyrics class
song = others.Lyrics("Space Oddity by Chris Hadfield")

# Get the Lyrics
lyrics = song.lyrics
```
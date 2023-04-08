The Image category provides an easy-to-use interface to retrieve images and save them locally. It allows you to retrieve images such as Bird, Cat, Fox, Raccoon and more. The category provides the ability to get the direct link to the image as well as save the image to your local machine by calling the `save_image()` function. With this category, you can easily fetch and save images for your project or personal use.

## _class_ **Bird**
Returns an image link of a bird.

#### Attributes
- **image_link** (str): The image link of the bird.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "bird.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "bird.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Bird class
bird = image.Bird()

# Get the image link of a bird
image_link = bird.image_link

# Save the bird image
bird.save_image("my_bird.png")
```

## _class_ **Cat**
Returns an image link of a cat.

#### Attributes
- **image_link** (str): The image link of the cat.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "cat.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "cat.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Cat class
cat = image.Cat()

# Get the image link of a cat
image_link = cat.image_link

# Save the cat image
cat.save_image("my_cat.png")
```

## _class_ **Dog**
Returns an image link of a dog.

#### Attributes
- **image_link** (str): The image link of the dog.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "dog.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "dog.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Dog class
dog = image.Dog()

# Get the image link of a dog
image_link = dog.image_link

# Save the dog image
dog.save_image("dog.png")
```

## _class_ **Fox**
Returns an image link of a fox.

#### Attributes
- **image_link** (str): The image link of the fox.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "fox.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "fox.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Fox class
fox = image.Fox()

# Get the image link of a fox
image_link = fox.image_link

# Save the fox image
fox.save_image("fox.png")
```

## _class_ **Kangaroo**
Returns an image link of a kangaroo.

#### Attributes
- **image_link** (str): The image link of the kangaroo.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "kangaroo.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "kangaroo.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Kangaroo class
kangaroo = image.Kangaroo()

# Get the image link of a kangaroo
image_link = kangaroo.image_link

# Save the kangaroo image
kangaroo.save_image("kangaroo.png")
```

## _class_ **Koala**
Returns an image link of a koala.

#### Attributes
- **image_link** (str): The image link of the koala.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "koala.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "koala.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Koala class
koala = image.Koala()

# Get the image link of a koala
image_link = koala.image_link

# Save the koala image
koala.save_image("koala.png")
```

## _class_ **Panda**
Returns an image link of a panda.

#### Attributes
- **image_link** (str): The image link of the panda.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "panda.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "panda.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Panda class
panda = image.Panda()

# Get the image link of a panda
image_link = panda.image_link

# Save the panda image
panda.save_image("my_panda_img.png)
```

## _class_ **Pikachu**
Returns an image link of a pikachu.

#### Attributes
- **image_link** (str): The image link of the pikachu.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "pikachu.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "pikachu.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Pikachu class
pikachu = image.Pikachu()

# Get the image link of a pikachu
image_link = pikachu.image_link

# Save the pikachu image
pikachu.save_image("my_pikachu.png")
```

## _class_ **Raccoon**
Returns an image link of a raccoon.

#### Attributes
- **image_link** (str): The image link of the raccoon.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "raccoon.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "raccoon.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Raccoon class
raccoon = image.Raccoon()

# Get the image link of a raccoon
image_link = raccoon.image_link

# Save the raccoonimage
raccoon.save_image("my_raccoon.png")
```

## _class_ **RedPanda**
Returns an image link of a red panda.

#### Attributes
- **image_link** (str): The image link of the red panda.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "red panda.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "red panda.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the RedPanda class
red_panda = image.RedPanda()

# Get the image link of a bird
image_link = red_panda.image_link

# Save the red panda image
red_panda.save_image("my_red_panda.png")
```

## _class_ **Whale**
Returns an image link of a whale.

#### Attributes
- **image_link** (str): The image link of the whale.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "whale.png"_)</code>
Saves the image.

#### Parameters

- **name** (str, optional): Image name/path. Defaults to "whale.png".

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

#### Exceptions

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import image

# Create a new instance of the Whale class
whale = image.Whale()

# Get the image link of a whale
image_link = whale.image_link

# Save the whale image
whale.save_image("my_whale.png")
```
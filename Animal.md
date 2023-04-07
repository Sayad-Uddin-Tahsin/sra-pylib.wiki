The animal category provides classes and functions for working with various animals, such as cats, dogs, red pandas etc. These tools can be used to retrieve information about animals and perform tasks like saving images of animals. The documentation for this category includes information about each animal class and function, including their parameters, return values, and any exceptions they may raise. By using these tools, you can easily incorporate information and images of animals into your Python projects.

## _class_ **Bird**
Returns an image link and a fact about a bird.

#### Attributes
- **image_link** (str): The image link of the bird.
- **fact** (str): A fact about the bird.
- **raw** (dict): The raw JSON response from the API.


#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "bird.png"_)</code>
Saves the bird image.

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
from sra import animal

# Create a new instance of the Bird class
bird = animal.Bird()

# Get the image link and fact about the bird
image_link = bird.image_link
fact = bird.fact

# Save the bird image
bird.save_image("my_bird.png")
```

[//]: CAT

## _class_ **Cat**
Returns an image link and a fact about a cat.


#### Attributes
- **image_link** (str): The image link of the cat.
- **fact** (str): A fact about the cat.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "cat.png"_)</code>
Saves the cat image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "cat.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Cat class
cat = animal.Cat()

# Get the image link and fact about the cat
image_link = cat.image_link
fact = cat.fact

# Save the cat image
cat.save_image("my_cat.png")
```

[//]: Dog
## _class_ **Dog**
Returns an image link and a fact about a dog.


#### Attributes
- **image_link** (str): The image link of the dog.
- **fact** (str): A fact about the dog.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "dog.png"_)</code>
Saves the dog image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "dog.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Dog class
dog = animal.Dog()

# Get the image link and fact about the dog
image_link = dog.image_link
fact = dog.fact

# Save the dog image
dog.save_image("my_dog.png")
```

[//]: Fox
## _class_ **Fox**
Returns an image link and a fact about a fox.


#### Attributes
- **image_link** (str): The image link of the fox.
- **fact** (str): A fact about the fox.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "fox.png"_)</code>
Saves the fox image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "fox.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Fox class
fox = animal.Fox()

# Get the image link and fact about the fox
image_link = fox.image_link
fact = fox.fact

# Save the fox image
fox.save_image("my_fox.png")
```

[//]: Kangaroo
## _class_ **Kangaroo**
Returns an image link and a fact about a kangaroo.


#### Attributes
- **image_link** (str): The image link of the kangaroo.
- **fact** (str): A fact about the kangaroo.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "kangaroo.png"_)</code>
Saves the kangaroo image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "kangaroo.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Kangaroo class
kangaroo = animal.Kangaroo()

# Get the image link and fact about the kangaroo
image_link = kangaroo.image_link
fact = kangaroo.fact

# Save the kangaroo image
kangaroo.save_image("my_kangaroo.png")
```

[//]: Koala
## _class_ **Koala**
Returns an image link and a fact about a koala.


#### Attributes
- **image_link** (str): The image link of the koala.
- **fact** (str): A fact about the koala.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "koala.png"_)</code>
Saves the koala image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "koala.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Koala class
koala = animal.Koala()

# Get the image link and fact about the koala
image_link = koala.image_link
fact = koala.fact

# Save the koala image
koala.save_image("koala_image.png")
```

[//]: Panda
## _class_ **Panda**
Returns an image link and a fact about a panda.


#### Attributes
- **image_link** (str): The image link of the panda.
- **fact** (str): A fact about the panda.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "panda.png"_)</code>
Saves the panda image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "panda.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Panda class
panda = animal.Panda()

# Get the image link and fact about the panda
image_link = panda.image_link
fact = panda.fact

# Save the panda image
panda.save_image("panda_image.png")
```

[//]: Raccoon
## _class_ **Raccoon**
Returns an image link and a fact about a raccoon.


#### Attributes
- **image_link** (str): The image link of the raccoon.
- **fact** (str): A fact about the raccoon.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.


### <code>**save_image**(_name: str = "raccoon.png"_)</code>
Saves the raccoon image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "raccoon.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the Raccoon class
raccoon = animal.Raccoon()

# Get the image link and fact about the raccoon
image_link = raccoon.image_link
fact = raccoon.fact

# Save the raccoon image
raccoon.save_image("raccoon_image.png")
```

[//]: RedPanda
## _class_ **RedPanda**
Returns an image link and a fact about a red panda.

#### Attributes
- **image_link** (str): The image link of the red panda.
- **fact** (str): A fact about the red panda.
- **raw** (dict): The raw JSON response from the API.

#### Exceptions
- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### <code>**save_image**(_name: str = "red_panda.png"_)</code>
Saves the red panda image.

#### Parameters
- **name** (str, optional): The image name/path. Defaults to "red_panda.png".

#### Returns
- **[bool](https://docs.python.org/3/library/functions.html#bool)**: True if the image was successfully saved.

#### Exceptions
- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.
- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when the image fails to load.
- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when the image fails to save.

### Example
```py
from sra import animal

# Create a new instance of the RedPanda class
red_panda = animal.RedPanda()

# Get the image link and fact about the red panda
image_link = red_panda.image_link
fact = red_panda.fact

# Save the red panda image
red_panda.save_image("red_panda_image.png")
```
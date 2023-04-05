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
<details>

<summary><h3>Example 2</h3></summary>

```py
import sra

# Get the image link and fact about the bird without creating a new instance of the Bird class
image_link = sra.animal.Bird.image_link
fact = sra.animal.Bird.fact

# Save the bird image
sra.animal.Bird.save_image("my_bird.png")
```

</details>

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

<details>

<summary><h3>Example 2</h3></summary>

```py
import sra

# Get the image link and fact about the cat without creating a new instance of the Cat class
image_link = sra.animal.Cat.image_link
fact = sra.animal.Cat.fact

# Save the cat image
sra.animal.Cat.save_image("my_cat.png")
```

</details>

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

<details>

<summary><h3>Example 2</h3></summary>

```py
import sra

# Get the image link and fact about the dog without creating a new instance of the Dog class
image_link = sra.animal.Dog.image_link
fact = sra.animal.Dog.fact

# Save the dog image
sra.animal.Dog.save_image("my_dog.png")
```

</details>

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

<details>

<summary><h3>Example 2</h3></summary>

```py
import sra

# Get the image link and fact about the fox without creating a new instance of the Fox class
image_link = sra.animal.Fox.image_link
fact = sra.animal.Fox.fact

# Save the fox image
sra.animal.Fox.save_image("my_fox.png")
```

</details>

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

<details>

<summary><h3>Example 2</h3></summary>

```py
import sra

# Get the image link and fact about the kangaroo without creating a new instance of the Kangaroo class
image_link = sra.animal.Kangaroo.image_link
fact = sra.animal.Kangaroo.fact

# Save the kangaroo image
sra.animal.Kangaroo.save_image("my_kangaroo.png")
```

</details>


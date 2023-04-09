[//]: Base64_Main
# _class_ **WelcomeLeaveFree**
Make Welcome or Leave image for free!

#### Parameters

- **template_no** (int): The Template Integer. The theme integer must be within `1 - 7`
- **background** (str): The Background Image name
- **type** (str): Type for the Image
- **username** (str): Username of the User
- **avatar_url** (str): User Avatar URL (Format must be `.jpg` or `.png`)
- **discriminator** (str): User discriminator
- **guildName** (str): Guild Name
- **memberCount** (int): Guild Member Count
- **textcolor** (str): Text Color
- **key** (str): The API Key (no need to be valid)
- **font_no** (int, optional): Font Number Integer
- **Filename**(str, optional): The File name

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Base64 Encoded text

#### Exceptions
- [InvalidTemplate](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidtemplate): Raised when an invalid template integer is given. The theme integer must be within `1 - 7`.

- [InvalidBackground](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidbackground): Raised when an invalid background is given. The valid options for background are `stars`, `stars2`, `rainbowgradient`, `rainbow`, `sunset`, `night`, `blobday`, `blobnight`, `space`, `gaming1`, `gaming2`, `gaming3` or `gaming4`. Make sure to choose one of these options as background.

- [InvalidFont](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfont): Raised when an invalid font integer is given. The font integer must be within `1 - 10`.

- [InvalidType](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidtype): Raised when an invalid Type is given. Type must be `join` or `leave`.

- [InvalidTextColor](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidtextcolor): Raised when an invalid Text Color is given. Text Color must be `red`, `orange`, `yellow`, `green`, `blue`, `indigo`, `purple`, `pink`, `black` or `white`.

- [InvalidAvatarURL](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidavatarurl): Raised when the Avatar URL with unsupported file format is given rather than `.jpg` or `.png`.

- [InvalidFileFormat](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#invalidfileformat): Raised when an unsupported file format is given.

- [ImageRetrieveError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imageretrieveerror): Raised when fails to load the image.

- [ImageNotFound](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#imagenotfound): Raised when fails to save the image.

##### Returns

- **[bool](https://docs.python.org/3/library/functions.html#bool)**: Returns True if the image was successfully saved.

### Example
```py
from sra import welcome

# Save the Image
welcome.WelcomeLeaveFree(5, 'gaming4', 'join', 'Tahsin', avatar_url, '0242', "Random Server", 900, 'indigo', key="API_KEY")
```
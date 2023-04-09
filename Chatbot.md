## <code>**get_response**(_key: str, prompt: str_)</code>
Get response from Chatbot!

#### Parameters

- **text** (str): Access Key (at least tier 1)
- **prompt** (str): The message

##### Returns

- **[str](https://docs.python.org/3/library/functions.html#func-str)**: Chatbot Response

#### Exceptions

- [APITimeout](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apitimeout): Raised when the API takes too long to respond.
- [APIError](https://github.com/Sayad-Uddin-Tahsin/sra-pylib/wiki/Exceptions#apierror): Raised when the API returns an error.

### Example
```py
from sra import chatbot

# Get the Response
response = chatbot.get_response("Hi There!")
```
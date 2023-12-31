# Classes
Please refer to the sidebar, to check the features provided

## EndpointBase
This class serves as the foundation for constructing REST API endpoints. It provides methods for configuring the base URL, creating endpoints with specific paths and JSON data, and handling request specifications. Consider it as a Factory (perhaps we should explore renaming it?).

### Purpose
The purpose of this class is to establish a groundwork for endpoints. Many endpoints within a project share common properties such as their base path, file structure, authentication method, and more. This class is designed to store these variables, allowing you to create different endpoints without repeatedly defining common properties.

### Usage
The simplest form of an `EndpointBase` involves providing a Base URI:

`EndpointBase.builder("https://api.example.com")`

#### Additional Properties

##### `withJsonBasePath(Path jsonBasePath)`
Provides a base path for the JSON files. Every endpoint made with JSON (see makeWithJson) uses this path as the folder.

##### `withCookie(Cookie)`
This function enables you to add a cookie jar for all your requests. This can be beneficial for chaining requests.

##### `getRawRequest()`
This function returns the initial specification from the RestAssured library. Using this specification, you can configure other settings such as multipart, CSRF, content type, etc.

#### Endpoint Types
Various types of endpoints can be created using a Base.

##### `makeWithPath(String path)`
Creates a new Endpoint with the specified path relative to the base URL.

##### `makeWithJson(Path jsonPath)`
Creates a new Endpoint with the JSON data from the specified file.

##### `makeWithJson(String jsonPath)`
And overloaded function, where you can use `String` instead of the `Path`.

### Examples
For examples, please refer to the `tests` folder, which is regularly updated with every new feature. Keep in mind that we utilize various public APIs, so a unique base is employed for each test.

### Extending EndpointBase
If you wish to extend `EndpointBase` and introduce additional features, you can access all default settings via `getRawRequest()`. Ensure that you maintain the chain while adding settings to support readability.
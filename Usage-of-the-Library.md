# EndpointBase
This class serves as the foundation for constructing REST API endpoints. It provides methods for configuring the base URL, creating endpoints with specific paths and JSON data, and handling request specifications. Consider it as a Factory (perhaps we should explore renaming it?).

## Purpose
The purpose of this class is to establish a groundwork for endpoints. Many endpoints within a project share common properties such as their base path, file structure, authentication method, and more. This class is designed to store these variables, allowing you to create different endpoints without repeatedly defining common properties.

## Usage
The simplest form of an `EndpointBase` involves providing a Base URI:

`EndpointBase.builder("https://api.example.com")`

### Additional Properties

* `withJsonBasePath(Path jsonBasePath)`
  * Provides a base path for the JSON files. Every endpoint made with JSON (see makeWithJson) uses this path as the folder.

* `withCookie(Cookie)`
  * This function enables you to add a cookie jar for all your requests. This can be beneficial for chaining requests.

* `getRawRequest()`
  * This function returns the initial specification from the RestAssured library. Using this specification, you can configure other settings such as multipart, CSRF, content type, etc.

### Endpoint Types
Various types of endpoints can be created using a Base.

* `makeWithPath(String path)`
  * Creates a new Endpoint with the specified path relative to the base URL.

* `makeWithJson(Path jsonPath)`
  * Creates a new Endpoint with the JSON data from the specified file.

* `makeWithJson(String jsonPath)`
  * And overloaded function, where you can use `String` instead of the `Path`.

## Examples
For examples, please refer to the `tests` folder, which is regularly updated with every new feature. Keep in mind that we utilize various public APIs, so a unique base is employed for each test.

## Extending EndpointBase
If you wish to extend `EndpointBase` and introduce additional features, you can access all default settings via `getRawRequest()`. Ensure that you maintain the chain while adding settings to support readability.

***

# Endpoint
This class represents a REST API endpoint, providing methods for configuring parameters, request types, adding a body, and incorporating validators for the specified endpoint.

## Purpose
An `Endpoint` instance represents a request with a specific path, encompassing details about method types, expected output schemas, and more.

## Usage
To create an `Endpoint` conveniently, you must provide an [Endpoint Base](#EndpointBase) instance. You can instantiate this endpoint using the base class (refer to [Endpoint Types](#endpoint-types)).

### Properties
Various properties can be configured using specific functions:
* **Body**
  * Chain your endpoint with `setBody(String body)`. Strings of a JSON object are also allowed.
* **Parameters**
  * If you have parameters for the request, you can send them to the `addParam(Map<String,String> kv)` function. Inside this function, use a `Map<String,String>`, a map of keys and values. Immutable variables are also allowed, such as `Map.of("k1","v1","k2","v2")`.
* **Path**
  * To change the path of the endpoint after creation, use the `withPath(String path)` function.
* **Type**
  * To alter the HTTP Method type of the request, use the `withType(MethodType type)` function. `MethodType` is an enum.
* **Validator**
  * If you want to validate the response JSON after receiving the response, upload the schema using the `withValidator(String schema)` function. For more information about validators, refer to the [Validators](#Validator) class.

## Extending Endpoint
Extending this class is not recommended as it relies on the [Endpoint Base](#endpointbase) class. However, if you still want to extend this class, check the `send()` function for an example of request execution to provide one.
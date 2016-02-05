##Safety
Business is coded in action classes extending either from [`SafeAction`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/http/SafeAction.java), or [`UnsafeAction`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/http/UnsafeAction.java), and using POJOs to define input/output parameters. 

According to [rfc7231](http://www.rfc-editor.org/rfc/rfc7231.txt) section 4.2.1:
> ... Request methods are considered "safe" if their defined semantics are
   essentially read-only; i.e., the client does not request, and does
   not expect, any state change on the origin server as a result of
   applying a safe method to a target resource.  Likewise, reasonable
   use of a safe method is not expected to cause any harm, loss of
   property, or unusual burden on the origin server...

### `SafeAction`
This base clase is used to implement *safe* business logic, that is, logic that has no side-effects expected by the user. Results of these actions are [cacheable](#caching), and both `GET` and `POST` request methods are allowed.

Example:
```java
public class HelloWorldAction extends SafeAction<String, String> {
    @Override
    public Cacheable<String> execute(String name) {
        return Cacheable.forForever("Hello " + name + "!");
    }
}
```

### `UnsafeAction`
On the other hand, this class is used to implement *unsafe* business logic, that has side-effects expected by the user, like for example, a state change in a business model.

Results of these actions are not cacheable, and only the `POST` request method is allowed.

Example:
```java
public class CheckoutAction extends UnsafeAction<Void, Void> {
    @Override
    public void execute() throws Exception {
        // get shopping cart from HttpSession
        // start transaction
        // update stock
        // perform payment
        // end transaction
    }
}
```

##Idempotence
Action idempotence is specified by the method [`HttpAction.isIdempotent()`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/http/HttpAction.java).

An idempotent action is an action that can be executed many times without different outcomes.

Action idempotence determines the HTTP methods allowed in the request and is important in building a fault-tolerant API, since gives freedom to intermediary agents in the client-to-server communication, to retry such idempotent requests in case of a communication failure.

By definition `SafeAction.isIdempotent()` always returns `true`

By default `UnSafeAction.isIdempotent()` returns `false`, and this can be overridden in action implementation.

## Streaming
Services can accept/return binary (non-JSON) payloads. This is possible due to the [binary attachments](https://github.com/brutusin/json#streaming-api) support of JSON SPI.

### Request
Services accepting binary payloads define inside their inputs, properties of type `InputStream` or [`MetaDataInputStream`](https://github.com/brutusin/commons/blob/master/src/main/java/org/brutusin/commons/io/MetaDataInputStream.java).

The HTTP request in this case has to be a multipart `POST` with a part (file upload) per stream. Input JSON data in the request must have a unique (string) value per stream matching the field name of the corresponding part. Parts corresponding to form fields must be present in the request body before file parts.

>**Implementation note:**
>Given that the number of file parts is known in advance (can be inferred from the input data and schema), the framework only needs to save to disk (see `upload-folder` [init param](#servlets-init-params)) the first files, being able to pass the last part stream directly to the action (if the action returns a binary payload all file parts are serialized, since duplex communication is not allowed in HTTP, and response writing must be started after finishing request reading). This way, last file part is recommended to be the largest one.

Request creation is simplified by the usage of the provided [javascript API](#javascript-client-api).

>Click [here](http://jsonsrv.brutusin.org/srv3?id=upload&schema=I&human=true#execute) to see a live example a service supporting binary uploading.

#### Response
Actions can return arbitrary (non-JSON) payloads to the client if their output class is an instance of [StreamResult](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/StreamResult.java).

>Click [here](http://jsonsrv.brutusin.org/srv3?id=logo) to see a live example a service supporting binary downloading.

### Dynamic schemas
Dynamic schemas are JSON schemas with a [`dependsOn`](https://github.com/brutusin/json/blob/master/schema.extension.md#additional-schema-properties) property.

They represent subschemas that can change depending on the value of other parts of the data and allow the creation of interactive [dynamic forms](https://github.com/brutusin/json-forms#dynamic-schemas) depending on bussiness rules controlled by the server.

This framework supports actions having dynamic input schemas, and provides a built-in service ([`jsonsrv.schema-provider`](http://jsonsrv.brutusin.org/srv4?id=jsonsrv.schema-provider&schema=I&human=true#execute)) that resolves the actual schema (given an input data) of other services. 

The two building blocks for creating actions with dynamic schemas are: 
* [`@DependentProperty`](https://github.com/brutusin/json/blob/master/src/main/java/org/brutusin/json/annotations/DependentProperty.java) annotation, used in the action input to represent that a property schema depends on the value of other properties.
* [`DynamicSchemaProvider`](https://github.com/brutusin/json/blob/master/src/main/java/org/brutusin/json/DynamicSchemaProvider.java) interface, to be implemented by the action input, and responsible of resolving the actual schemas of their dependent properties.

>Click [here](http://jsonsrv.brutusin.org/srv3?id=logo&schema=I&human=true#execute) to see a live example a service supporting dynamic schemas.

###Allowed HTTP methods

                  |**`SafeAction`**       |**`UnSafeAction`**
------------------|-----------------------|---------------
**Idempotent**    | **`GET*`**,`POST`,`PUT`|`POST`,**`PUT*`**   
**Non-idempotent**|                       |**`POST*`**     
(\*) *recommended method*

###Supported HTTP parameters

Parameter    | Description
------------ | -------------
**`id`**     | Id of the service to execute, as registered in the configuration file
**`input`**  | json representation of the input
**`schema`** | Set it to `i` or `o` to return the schema of the input or output of the service respectively

###Built-in services

Id                       | Description                                | Special URL                              
-------------------------|-------------------------------------| ----------------------------------
[`jsonsrv.version`](http://jsonsrv.brutusin.org/srv4?id=jsonsrv.version&schema=I&human=true#execute)| Returns jsonsrv version|
[`jsonsrv.services`](http://jsonsrv.brutusin.org/srv4?id=jsonsrv.services&schema=I&human=true#execute)|Returns service listing| [`srv`](http://jsonsrv.brutusin.org/srv4)  
[`jsonsrv.schema`](http://jsonsrv.brutusin.org/srv4?id=jsonsrv.schema&schema=I&human=true#execute)|Returns service input/output schemas| [`&schema=i`](http://jsonsrv.brutusin.org/srv4?id=hello&schema=i) [`&schema=o`](http://jsonsrv.brutusin.org/srv4?id=hello&schema=o)       
[`jsonsrv.schema-provider`](http://jsonsrv.brutusin.org/srv4?id=jsonsrv.schema-provider&schema=I&human=true#execute)| Resolves actual schemas|           


## Action life-cycle
Services handle all requests using a single action instance (see [thread-safety issues](#threading-issues)) whose life-cycle is as follows:

1. **`init(Map<String, JsonService> services)`**:  
Called once on initialization. The service mappings are loaded from the configuration file, and for each mapping, an instance of the action is created and bound to the service id. Once all the services are created, each service action is initialized via this method.
2. **`execute(I input)`**: Potentially called multiple and synchronous times to serve client requests.
3. **`void destroy()`** Called once on undeployment. The web container calls `destroy()` on the framework servlet and this forward the notification to all the service actions, in order to allow them to release their resources, if any.
 
## Implementation details
###JSON SPI
This module makes use of the [JSON SPI](https://github.com/brutusin/commons/tree/master/src/main/java/org/brutusin/commons/json/spi), so a JSON service provider like [json-provider](https://github.com/brutusin/json-cprovider) is needed at runtime. The choosen provider will determine JSON serialization, validation, parsing and schema generation.

###Threading issues
The framework creates a single action instance per service to serve all requests, that is, actions will run on a multithreaded environment, so be aware that they must handle concurrent requests and be careful to synchronize access to shared resources.

###Response object and error handling
All HTTP requests processed by the framework return a JSON payload meeting the following schema:
```json
{
  "type": "object",
  "properties": {
    "error": {
      "type": "object",
      "properties": {
        "code": {
          "type": "integer",
          "required": true
        },
        "meaning": {
          "type": "string",
          "required": true
        },
        "message": {
          "type": "string",
          "required": true
        },        
		"data": {
          "type": "any"
        }
      }
    },
    "value": {
      "type": "any"
    }
  }
}
```
being the `value` property schema dependent on the action queried (in fact, being the schema of the output of the action). 

The following error codes are defined, aligned with the [JSON_RPC 2.0 specification](http://www.jsonrpc.org/specification#error_object):

Code | Meaning  | Description
------| ------- | ---------
-32700|Parse error|Invalid JSON was received by the server. An error occurred on the server while parsing the JSON input
-32601|Service not found|The service does not exist / is not available
-32602|Invalid input|Invalid service input. Returned when received input does not meet schema restrictions and when action `execute(..)` method throws an `IllegalArgumentException` 
-32000|Security error| In case of a `SecurityException` thrown by action method `execute(..)`
-32001|Application error|Error contemplated by the application logic. In case of a checked exception thrown by action method `execute(..)`
-32002|HTTP invalid method|The request method is not allowed by target resource. In case of a GET request to an unsafe action.
-32603|Internal error|In an internal error occurs or action method `execute(..)` throws an unchecked (runtime) exception.

###HTTP response
Although HTTP responses can be decorated using [custom renderers](#custom-renderers), the default behaviour is as follows:
####Status codes
Depending on the returned JSON payload, the following status codes are returned:

[HTTP response status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes)| Case
------| ------- |
200/304 | if `error` is `null` or `error.code` equals `-32001`  (see [Caching section](#caching) for more details)
400 | if `error.code` equals `-32700` or `-32602`
403 | if `error.code` equals `-32000`)
404 | if `error.code` equals `-32601`)
405 | if `error.code` equals `-32002`)
500 | any other error

####Content-Type header
`Content-Type:application/json` for JSON payloads. 

For [Non-JSON payloads](#non-json-payloads), `StreamResult.getContentType()` is used.

####Caching
HTTP caching allows to:

1. Reduce incoming request by allowing client caches to serve cached responses during a specific period ot time.
2. Provide revalidation mechanisms that allow avoding retransmission of unchanged data (conditional requests) 

The framework automatically handles HTTP caching depending on these factors: 
* Action being *safe*.
* [`Cacheable.getCachingInfo()`](src/main/java/org/brutusin/jsonsrv/caching/CachingInfo.java) value returned by `SafeAction.execute()`
* Conditional request header `If-None-Match` present.

**Caching algorithm**:

* If an error occurred (except `-32000`) or execution `CachingInfo` is `null` or action is unsafe, then the response is considered not cacheable and the following HTTP headers are returned:
```
Expires:Thu, 01 Jan 1970 00:00:00 GMT
Cache-Control:max-age=0, no-cache, no-store
Pragma:no-cache
```
* Else, if the action is safe, then the response is considered cacheable and the following HTTP headers are returned:
```
Expires:Thu, 01 Jan 1970 00:00:00 GMT
Cache-Control:max-age={$maxAge}, {public|private}, [{no-store}]
Etag: W/"{$etag}
```
with `Cache-Control` values obtained from the execution `CacheInfo`, and `etag` computed as a `MD5` hash of the payload (for JSON responses), or the last modification date (for binary responses). Additionally, if the request is conditional and etags match, then the response status code is set to `304 (NOT MODIFIED)` and no payload is returned.

**Note on `POST` requests**: When a *POST* request is received, all responses allowing caching additionally contain  a `Content-Location` header pointing to the url of the *GET* version, as explained in ([rfc7231](http://www.rfc-editor.org/rfc/rfc7231.txt) 4.3.3):
> ... POST caching is not widely implemented.  For cases where an origin server wishes the client to be able to cache the result of a POST in a way that can be reused by a later GET, the origin server MAY send a 200 (OK) response containing the result and a Content-Location header field that has the same value as the POST's effective request URI...

**Note on `Expires` header**: An `Expires` header with an outdated value `Thu, 01 Jan 1970 00:00:00 GMT` is returned in every response regardless of the case. This action is performed in order to avoid HTTP 1.0 caches contradicting the directives of the `Cache-Control` header, at the cost of disabling caching for them.
> An origin server might wish to use a relatively new HTTP cache control feature, such as the "private" directive, on a network including older caches that do not understand that feature. The origin server will need to combine the new feature with an Expires field whose value is less than or equal to the Date value. This will prevent older caches from improperly caching the response.

See [rfc2616 sec14.9.3](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.9.3) for more details.

### Getting servlet objects from actions
Despite of being business oriented, actions might need to use some servlet-related objects, like request, response, session, application ... 

For this purpose,  the helper class [JsonActionContext](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/JsonActionContext.java) exists. By making use of thread-locality, this class lets the executing action access their current servlet-related objects, by simply calling `JsonActionContext.getInstance()` in a static way.

##Adding services documentation
For each action, an optional description file can be attached, containing user documentation in [markdown](http://daringfireball.net/projects/markdown/) syntax. The framework automatically looks for this resource under the following classloader name: 

* Given an action class with qualified `foo.Bar`
* The description file will be searched at `foo/Bar.md`

>The following tool is provided to help with markdown validation: http://brutusin.org/utils/markdown

##Configuration and extensions

### Custom renderers
Once the framework servlet has processed the request and generated a JSON message to be returned, it sets the status code and the content type of the response and delegates the response rendering (writing to the HTTP response body) to a [Renderer](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/plugin/Renderer.java).
The [default renderer](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/impl/DefaultRenderer.java) simply writes the payload to the response writer:
```java
resp.getWriter().print(json); // being resp a HttpServletResponse
``` 
More advanced functionality can be plugged using custom renderers; for example, [jsonsrv-human-renderer](https://github.com/brutusin/jsonsrv-human-renderer) module that adds and extra "human" mode that eases service testing and improves readability, by the automatic creation of HTML forms from the input schema of the service.

In the following sections, it is explained how to configure a custom render. 

### Servlets init-params
The following optional init-params are supported by both [JsonServlet](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/JsonServlet.java), [SpringJsonServlet](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/SpringJsonServlet.java):
* `schema-parameter-disabled`: Accepts a boolean value for disabling schema queries. Default value is `false` (enabled)
* `renderer`: Class name to the custom render to use. If not specified, the default renderer is used 
* `render-param`: Additional parameter to be passed to the custom renderer, accessible via its `getInitParam()` method
* `access-control-allow-origin`: Determines the presence and value of an `Access-Control-Allow-Origin` HTTP response header in order to enable [CORS](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing) (if not specified, the header is not present in the responses).
* `upload-folder`: Upload temporary folder. `System.getProperty("java.io.tmpdir")` by default
* `upload-max-request-size`: Maximum size over all uploaded files. 
* `upload-max-file-size`: Maximum size per uploaded file. 

Additionaly, only for [SpringJsonServlet](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/SpringJsonServlet.java):
* `spring-cfg`: Path to an additional (all `jsonsrv.xml` in classpath are always used) spring configuration file to use,

### Servlets overridable methods
The following  [JsonServlet](//github.com/brutusin/jsonsrv/tree/master/src/main/java/org/brutusin/jsonsrv/JsonServlet.java) methods can be overriden:
* `protected ClassLoader getClassLoader()`: Lets specify a different *ClassLoader* for loading the pluggable resources (configuration file, action classes and render class). If not overridden, `JsonServlet.class.getClassLoader()` is returned.
* `protected Map<String, JsonAction> loadActions()`: To change the way actions are loaded.
* `protected List<String> getSupportedInitParams()`: If subclasses add new `init-param` parameters they have to be declared to be used. 

##Javascript client API
[brutusin-jsonsrv.js](//github.com/brutusin/jsonsrv/tree/master/src/main/resources/META-INF/resources/jsonsrv/brutusin-jsonsrv.js) client library is directly accesible under the following url:

```html
<script src="{$app-context-root}/jsonsrv/brutusin-jsonsrv.js"></script>
```
```javascript
var jsonsrv = brutusin["jsonsrv"].load(endpoint);
```
### `jsonsrv` API
* `ajax(ajaxParam)`: Executes a service asynchronously.
  * `ajaxParam.service`: Service identifier. Informs the [`id`](#supported-http-request-parameters) request parameter
  * `ajaxParam.input`: Service input (object compatible with the service input JSON schema). Informs the [`input`](#supported-http-request-parameters) request parameter
  * `ajaxParam.files:` Associative array. An entry for each property inside `input` corresponding to a string property with schema format equal to `inputstram`. As value a [`FileList`](https://developer.mozilla.org/en/docs/Web/API/FileList) object with one file (the rest are ignored). See [streaming section](#streaming) for more details. This API automatically sorts the file parts according to an ascending file length in order to minimize intermediate upload storage to disk.
  * `ajaxParam.load`: `function(response, status, statusText)` Callback function to be notified after request completion.
    * `response`: javascript object or blob
    * `status`: HTTP status code
    * `statusText`: HTTP status code description
  * `ajaxParam.progress`: `function(evt)` Progress callback, being evt of type [`ProgressEvent`](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent).
  * `ajaxParam.params`: Optional associative array. Additional HTTP parameters to be passed in the request.
* `submit(submitParam)`: Performs synchronous form submission, that probabily (unless response has an attachment disposition) leads to a document reload. `submitParam` has the same properties as `ajaxParam` except callbacks`load` and `progress`.

>See live [JSFiddle](http://jsfiddle.net/idelvall/djcfrg7k/).

##Security
Framework servlets can be secured by [standard JEE declarative means](https://docs.oracle.com/cd/E19798-01/821-1841/bncat/index.html).

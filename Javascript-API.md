Brutusin-RPC offers a Javascript-API that facilitates client-side integration:

## Usage:
Include in the `header` section of the JSP rendering the client-side HTML:
```javascript
<script src="rpc/brutusin-rpc.js"></script>
<script language='javascript'>
	var http = brutusin["rpc"].initHttpEndpoint("<%=request.getContextPath() + org.brutusin.rpc.RpcConfig.getPath()+"/http"%>");
	var wskt = brutusin["rpc"].initWebsocketEndpoint("<%=request.getContextPath() + org.brutusin.rpc.RpcConfig.getPath()+"/wskt"%>");
</script>
```

## `rpcResponse`: JSON-RPC response object

http://www.jsonrpc.org/specification#response_object

## HTTP API
### `http.ajax(ajaxParam)`
Executes a HTTP service via asynchronous AJAX.

|Property             |Type                   |Description                   |
|---------------------|-----------------------|------------------------------|
|`ajaxParam.service`  |`string`               |HTTP service id to execute    |
|`ajaxParam.input`    |`object`               |HTTP service input object     |
|`ajaxParam.files`    |`object`               |Associative array. An entry for each property inside `input` corresponding to a `string` property with schema `format` equal to `inputstram`. As value a [`FileList`](https://developer.mozilla.org/en/docs/Web/API/FileList) object with one file (the rest are ignored). This API automatically sorts the file parts according to an ascending file length|
|`ajaxParam.load`     |`function(rpcResponse)`|Response callback|
|`ajaxParam.progress` | `function(evt)`       |Progress callback, being ´evt´ of type [`ProgressEvent`](https://developer.mozilla.org/en-US/docs/Web/API/ProgressEvent)|

### `http.submit(submitParam)`
Executes a HTTP service via HTML form submission. 

Performs synchronous form submission, that probably (unless response has an attachment disposition) leads to a document reload. `submitParam` has the same properties as `ajaxParam` except callbacks `load` and `progress`.

## Websocket API
### `wskt.exec(execParam)`
Executes a Websocket service.

`execParam` has the same properties as `ajaxParam` except callbacks `progress` and ´files´.

### `wskt.subscribe(topic, callback)

Subscribes current session to the specified topic.

|Property    |Type                   |Description                   |
|------------|-----------------------|------------------------------|
|`topic`     |`string`               |Id of the topic to subscribe  |
|`callback`  |`function(message)`    |Callback function to be executed on arrival of messages. Message structure depends on the topic|

### `wskt.unsubscribe(topic)

Unsubscribes current session from the specified topic.
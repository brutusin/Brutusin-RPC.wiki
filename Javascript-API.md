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

## HTTP API
### `http.ajax(ajaxParam)`
Executes a service via AJAX.

|Property           |Type      |Description               |
|-------------------|----------|--------------------------|
|`ajaxParam.service`|`string`  |HTTP service id to execute|
|`ajaxParam.input`  |`object`  |HTTP service input object |
|`ajaxParam.load`   |`function(rpcResponse)`|Response callback         |


### `http.submit(submitParam)`

## Websocket API
### `wskt.exec(execParam)`
### `wskt.subscribe(topic, callback)
### `wskt.unsubscribe(topic, callback)
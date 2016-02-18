Brutusin-RPC seamless integrates with [Spring security](http://projects.spring.io/spring-security/).

## Websockets
The framework uses JSR-356 Websockets, with a custom implementation to integrate with Spring security with the following characteristics:
- Websocket enpoint is deployed behind spring `springSecurityFilterChain`
- In order to avoid CSRF attacks the following origin verification algorithm is performed (see [`WebsocketEndpointConfigurator`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-impl/src/main/java/org/brutusin/rpc/websocket/WebsocketEndpointConfigurator.java)): 
  1. If the handshake request doesn't have an `Origin` header skip validation
  2. If a `accessControlOriginHost` environment variable has been configured, verify `Origin` header matches this value
  3. Else (default case): Verify `Origin` and `Host` header values match
- Access `getPrincipal()` and `isUserInRole(String roleName)` from `WebsocketActionSupport.getInstance()`

## Example
See [`rpc-demo-security-jar`](https://github.com/brutusin/Brutusin-RPC/tree/master/rpc-demos/rpc-demo-security-jar) demo project
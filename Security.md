Brutusin-RPC seamless integrates with [Spring security](http://projects.spring.io/spring-security/).

## Configuration
Configuration can be performed according to the [*AbstractSecurityWebApplicationInitializer without Existing Spring*](http://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/reference/htmlsingle/#abstractsecuritywebapplicationinitializer-without-existing-spring) topic.

## Usage
Programmatic security via `getPrincipal()` and `isUserInRole(String roleName)` obtained from [`RpcActionSupport.getInstance()`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-api/src/main/java/org/brutusin/rpc/RpcActionSupport.java).

Non-authorized action executions must throw a `java.lang.SecurityException`.

## Spring CSRF tokens
Add the following [Spring CSRF](https://docs.spring.io/spring-security/site/docs/current/reference/html/csrf.html) meta tags to your client pages using the [Javascript API](Javascript-API):
```html
<meta name="_csrf" content="${_csrf.token}"/>
<meta name="_csrf.parameterName" content="${_csrf.parameterName}"/>
<meta name="_csrf_header" content="${_csrf.headerName}"/>
```
The Javascript API will make use of them as needed.

## Websockets
The framework uses JSR-356 Websockets, with a custom implementation to integrate with Spring security with the following characteristics:
- Websocket enpoint is deployed behind spring `springSecurityFilterChain`
- In order to avoid CSRF attacks the following origin verification algorithm is performed (see [`WebsocketEndpointConfigurator`](https://github.com/brutusin/Brutusin-RPC/blob/master/rpc-impl/src/main/java/org/brutusin/rpc/websocket/WebsocketEndpointConfigurator.java)): 
  1. If the handshake request doesn't have an `Origin` header skip validation
  2. If a [`org.brutusin.rpc.cors-host`](https://github.com/brutusin/Brutusin-RPC/wiki/Configuration#environment-variables) environment variable has been configured, verify `Origin` header matches this value
  3. Else (default case): Verify `Origin` and `Host` header values match

## Example
See [`rpc-demo-security-jar`](https://github.com/brutusin/Brutusin-RPC/tree/master/rpc-demos/rpc-demo-security-jar) demo project
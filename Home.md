# Brutusin-RPC
<p align="center">
    <img src="https://github.com/brutusin/Brutusin-RPC/wiki/img/brutusin-logo_small.png" alt="Brutusin-RPC shiny logo">
</p>

Brutusin-RPC is an open-source Java EE microframework for developing server-side components (services and messaging topics) for single-page applications ([SPA](https://en.wikipedia.org/wiki/Single-page_application)) with minimal effort. 

## Components
- JSON-RPC services (over HTTP or websockets)
- Messaging topics for server to client notifications (over websockets)

## Built for Productivity
Just code it ([strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern)):
```java
@Description("A demo greeting service")
public class HelloAction extends WebsocketAction<String, String> {
    @Override
    public String execute(String input) throws Exception {
        return "Hello " + input + "!";
    }    
}
```
... run it (embedded Tomcat runtimes 8 provided):
```java
public static void main(String[] args) throws Exception {
    Server.test(new HelloAction());
}
```
... test it (functional test module provided):


[[img/hello-action-doc-test.png]]

... then integrate it into the application ([Spring IoC](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html)):
```xml
<bean id="wsk.hello" class="org.brutusin.demo.HelloAction"/>
```
... and use it client-side  (javascript client API provided):

```javascript
wsk.exec({
    service: "wsk.hello",
    input: "world!",
    load: function (response) {alert(response.result);}
});
```
## Built for Maintainability
One of its main goals is maintainability. 
- Builtin services. Descriptive API
- Builtin functional testing and repository module.
- Built over Spring IoC
- Artifact documentation

## HTTP aware
It makes the developer aware of several HTTP considerations that are often neglected, like caching, safety and idempotence, with important consequences in performance and reliability.

The framework also, transparently handles and takes advantage of other HTTP features, like response status codes, cache validation and multipart requests processing.

## Oriented to ["The twelve-factor app"](http://12factor.net) methodology
- Applications can be deployed in any JEE web container (Servlet 3.0, Websocket 1.1) or run as standalone applications with the embedded Tomcat 8 runtimes. 
- All configuration is done via environment variables.
- In standalone mode, logs are written to the standard streams.

## Why JSON-RPC and not REST?
REST is often compared with RPC, but the truth is they are not comparable entities. REST is very concrete (an architectural style bound to the HTTP protocol) whereas RPC is a generic abstract protocol whose only contract is to perform remote method invocations. 

This framework uses [JSON-RPC](http://www.jsonrpc.org/specification) over two different transports: HTTP and websockets. The first of them fully exploits the HTTP specific semantics for caching, safety, idempotence, cache validation, and the second is targeted at scenarios demanding high frequency calls.

On the other hand, and the big win over other REST solutions is that, making (transparent) use of [JSON Schema](http://json-schema.org/latest/json-schema-core.html), the framework provides builtin services that describe other's input and output messages, letting an arbitrary complexity in the message structure without compromising usability and allowing client automatization.

## Live demo
http://demo.rpc.brutusin.org
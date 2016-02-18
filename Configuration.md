All configuration is done via OS environment variables:

## Environment variables

|Environment variable| Description| Default value|
|--------------------|------------|--------------|
|`PORT`                |Embedded server HTTP port|`8080`|
|`org.brutusin.rpc.server-uri-encoding`| URI encoding for non-embedded environments | `ISO-8859-1`
|`org.brutusin.rpc.cors-host`|Used for informing `Allow-Control-Allow-Origin` HTTP response header and for validating Websocket handshake origin server-side||
|`org.brutusin.rpc.http-path`|URL root path for HTTP and websocket endpoints|`"/rpc"`|
|`org.brutusin.rpc.include-builtin-services`|Deploy builtin services|`true`|
|`org.brutusin.rpc.include-env-service`|Deploy service showing environment variables values|`true`|
|`org.brutusin.rpc.upload.folder`|Temp folder for uploads||
|`org.brutusin.rpc.upload.max-file-size`|Upload file max bytes|`Long.MAX_VALUE`|
|`org.brutusin.rpc.upload.max-request-size`|HTTP multipart request max bytes|`Long.MAX_VALUE`|

## Tomcat environment variables
https://tomcat.apache.org/tomcat-8.0-doc/config/systemprops.html

## Environment viewer service
If the environment property `org.brutusin.rpc.include-env-service` is not set to `false` the framework will deploy a service with id `rpc.http.environment` that shows the actual value of the environment variables for that deployment.

>Note: Click [here](http://demo.rpc.brutusin.org/rpc/repo/#http-services/rpc.http.environment) to see a live example

 
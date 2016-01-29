##Maven dependency [![Maven Central Latest Version](https://maven-badges.herokuapp.com/maven-central/org.brutusin/rpc/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.brutusin/rpc/)

This library is accessible through the Maven Central Repository. Create a new maven project (`jar` or `war` packaging) and add the following dependency to your pom.xml:
```xml
<dependency>
    <groupId>org.brutusin</groupId>
    <artifactId>rpc</artifactId>
    <version>x.y.z</version>
</dependency>
```
>Click [here](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.brutusin%22%20a%3A%22rpc%22) to see the latest available version released to the Maven Central Repository.
>If you are not using maven and need help you can ask [here](https://github.com/brutusin/rpc/issues).

## Hello world application
In this quick example you are going to create an JSON-RPC over HTTP, safe service, whose responses can be cached for 1 hour in the browser cache.
### Input and output message classes
Input class:
```java
package org.brutusin.demo.complex;

import org.brutusin.json.annotations.JsonProperty;

public class Person {

    private String name;
    private Integer age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```
Output class:
```java
package org.brutusin.demo.complex;

public class Greeting {

    private String greeting;

    public String getGreeting() {
        return greeting;
    }

    public void setGreeting(String greeting) {
        this.greeting = greeting;
    }
}
```
### Action implementation
Actions define the behavior of the service, in this case, you are going to create a service that greets many people at the same time, that is, it receives an array of people: `Person[]`, and returns an array of greetings: `Greeting[]`. Additionally, since we are interested in a HTTP safe service, the respective framework base action is extended:
```java
package org.brutusin.demo.complex;

import org.brutusin.rpc.Server;
import org.brutusin.rpc.http.Cacheable;
import org.brutusin.rpc.http.SafeAction;

public class HelloWorldAction extends SafeAction<Person[], Greeting[]> {

    @Override
    public Cacheable<Greeting[]> execute(Person[] list) {
        if (list == null) {
            list = new Person[1];
        }
        Greeting[] ret = new Greeting[list.length];
        for (int i = 0; i < list.length; i++) {
            ret[i] = greetPerson(list[i]);
        }
        return Cacheable.forMaxHours(ret,1);
    }

    private Greeting greetPerson(Person person) {
        StringBuilder sb = new StringBuilder("Hello");
        Greeting ret = new Greeting();
        if (person != null) {
            if (person.getName() != null) {
                sb.append(" ");
                sb.append(person.getName());
            }
            if (person.getAge() != null) {
                sb.append(", you are ");
                sb.append(person.getAge());
                sb.append(" years old");
            }
        }
        sb.append("!");
        ret.setGreeting(sb.toString());
        return ret;
    }
    
    public static void main(String[] args) {
        Server.test(new HelloWorldAction());
    }
}
```
### Quick test
Run the previous executable class, and then, the default browser will open the functional testing module pointing at the newly created service. 

Now you can execute the service twice:

![Hello test](https://raw.githubusercontent.com/brutusin/rpc/master/doc/img/complex-hello-test.png) 

and check that browser is effectively caching the resource. 

![Hello cache](https://raw.githubusercontent.com/brutusin/rpc/master/doc/img/complex-hello-cache.png) 

### Registration

Register the service in the file `src/main/resources/brutusin-rpc.xml` ([Spring](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/beans.html) syntax):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
	   					   http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="http.hello" class="org.brutusin.demo.complex.HelloWorldAction"/>
</beans>
```

### Application running
Finally, after building the project you can run the complete application in different ways:

- If your project is a `war`: Deploy it into a web container supporting Servlet 3.0 and manually open the url: [http://localhost:8080/rpc/repo](http://localhost:8080/rpc/repo) (supposing your web container attached to the 8080 port)
- If your project is a `jar` you can either:
  - Run the jar with the following main class: `org.brutusin.rpc.Main`
  - Run one of the scripts (depending on you OS) located at `/target/bin` 

```
--target/bin
  |--webapp
  |--webapp.bat
```

You will see now the service repository in your browser:

![Hello cache repo](https://raw.githubusercontent.com/brutusin/rpc/master/doc/img/complex-hello-repo.png) 

with the newly created service with id `http.hello`.

> The rest of available services are the builtin services provided by the framework.

**Congratulations!!** you have just created an `org.brutusin:rpc` application with one HTTP service!

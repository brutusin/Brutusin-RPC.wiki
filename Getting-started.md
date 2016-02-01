This guide walks you through the process of creating a "hello world" JSON-RPC safe (over HTTP) service, whose responses can be cached for 1 hour in the browser cache.

>Requisites:
* JDK 1.8 or later
* Maven 3.0+

## Creating the project
The first step is to create the project structure by using the [`rpc-tomcat-jar`](https://github.com/brutusin/Brutusin-RPC/tree/master/rpc-archetypes/rpc-tomcat-jar) maven archetype.

In a directory of your choice, run the following maven command:
```properties
mvn archetype:generate -B -DarchetypeGroupId=org.brutusin -DarchetypeArtifactId=rpc-tomcat-jar -DarchetypeVersion=${version} -DgroupId=test -DartifactId=brutusin-rpc-demo -Dversion=1.0.0-SNAPSHOT
```
By substituting:
`${version}` with the latest version of the archetype [![Maven Central Latest Version](https://maven-badges.herokuapp.com/maven-central/org.brutusin/rpc-tomcat-jar/badge.svg)](https://maven-badges.herokuapp.com/maven-central/org.brutusin/rpc-tomcat-jar/)

and the following project structure will be created:
```
.
|-- brutusin-rpc-demo
|   |-- src/main
|   |   |-- java/test
|   |   |-- resources
|   |   |   |-- brutusin-rpc.xml
|   |-- pom.xml
```
then set the created project folder as working directory:
```sh
cd brutusin-rpc-demo
```

## Input and output message classes
Create the input class `test.Person` in the following location:
```
src/main/java/test/Person.java
```
Input class:
```java
package test;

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

Now create the output class `test.Greeting ` in the following location:
```
src/main/java/test/Greeting .java
```

Output class:
```java
package test;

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
## Action implementation
Actions define the behavior of the service, in this case, you are going to create a service that greets many people at the same time, that is, it receives an array of people: `Person[]`, and returns an array of greetings: `Greeting[]`. Additionally, since we are interested in a HTTP safe service, the respective framework base action has to be extended.

Create the action class `test.HelloWorldAction ` in the following location:
```
./src/main/java/test/HelloWorldAction .java
```
```java
package test;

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
## Action registration
Register the action in 
```
./src/main/resources/brutusin-rpc.xml
```
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
	   					   http://www.springframework.org/schema/beans/spring-beans.xsd">


 <bean id="hello" class="test.HelloWorldAction"/>
 
</beans>
```

## Project build
Build the project running the following maven command:
```sh
mvn clean package
```

## Quick test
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
- Using the autogenerated execution scripts (depending on you OS) located at `/target/bin`
```
--target/bin
  |--exec
  |--exec.bat
```
- Via maven
```sh
mvn exec:exec -Dexec.executable=java -Dexec.args="-classpath %classpath org.brutusin.rpcMain"
```
- Additionally if your project packaging is `war`: Deploy it into a web container supporting Servlet 3.0

You will see now the service repository in your browser:

![Hello cache repo](https://raw.githubusercontent.com/brutusin/rpc/master/doc/img/complex-hello-repo.png) 

with the newly created service with id `http.hello`.

> The rest of available services are the builtin services provided by the framework.

**Congratulations!!** you have just created an `org.brutusin:rpc` application with one HTTP service!
This document describes the technologies we chose for this homework. 

## Overall structure

The overall structure of the CAFF store is the following:

- Server
  - Capable of storing data
  - Capable of serving requests
  - Capable of processing CAFFs via a native component
  - Communicates with the clients via the internet
- Client
  - Capable of displaying the data from the server
  - Capable of modifying the data on the server

## Native component

The task of the native component is to parse CAFFs in an efficient way. To achieve this goal, the native component will be implemented in [C](https://en.wikipedia.org/wiki/C_(programming_language)).

## Server side

The databases will be implemented via a [MySQL](https://www.mysql.com/) server. This technology was chosen for its robustness and enterprise grade security features.

The server side will be implemented in [Java](https://www.java.com/en/) using the [Spring Boot Framework](https://spring.io/projects/spring-boot), which can be used to develop web servers that scale, 

The layer between the database server and the server side application will be implemented in [Hibernate](https://hibernate.org/), which is a widely used ORM in the Java ecosystem, and integrates with both MySQL and Spring Boot.

Finally, the server side application will communicate with the native component using the [JNI](https://en.wikipedia.org/wiki/Java_Native_Interface). 

## Client side

The client side application will be implemented as an [Android](https://www.android.com/), using [Java](https://www.java.com/en/) and [Kotlin](https://kotlinlang.org/).
 
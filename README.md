# GymLife Java Web Application

This project packages the GymLife static website as a Spring Boot application with a WAR artifact. The original pages and assets are served from the WAR root.

## Requirements

- Java 17 or newer
- Maven 3.9 or newer

## Build

```shell
mvn clean package
```

The generated artifact is `target/gymlife.war`.

## Run locally

```shell
mvn spring-boot:run
```

Open `http://localhost:8080/` in a browser.

## Deploy

Deploy `target/gymlife.war` to a Servlet 6 compatible container such as Tomcat 10.1 or newer. The application also includes an embedded server for local Spring Boot execution.
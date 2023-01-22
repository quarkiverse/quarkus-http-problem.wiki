## Built in Exception Mappers
Here's a list of Exceptions for which this extension provides mappers, along with comparison between `quarkus-resteasy-problem` and raw `quarkus-resteasy-jackson`.


### `javax.validation.ConstraintViolationException` 
Thrown by Hibernate Validator (`@Valid`)

Given:
```java
@GET
@Path("/hello/{which_continent}")
@Produces(MediaType.APPLICATION_JSON)
public String hello(
        @PathParam("which_continent") @Valid @Length(min = 5) @NotNull String whichContinent,
        @QueryParam("message") @Valid @Length(min = 15) @NotNull String messageParameter
) {
    return "Hello RESTEasy from " + whichContinent + " with message: " + messageParameter;
}
```
When
```shell
curl `http://localhost:8080/hello/asia?message=konnichiwa`
```
Then:
| quarkus-resteasy-problem (all resteasy versions) | quarkus-resteasy-jackson/jsonb | quarkus-resteasy-reactive-jackson/jsonb |
|--------------------------|--------------------------|-----------------------------------|
| <pre>HTTP/1.1 400 Bad Request<br>Content-Type: application/problem+json<br><br>{<br>  "status": 400,<br>  "title": "Bad Request",<br>  "instance": "/hello/asia",<br>  "violations" : [<br>    {<br>      **"field": "which_continent"**,<br>      **"in": "path"**,<br>      "message": "length must be between 5 and 2147483647"<br>    },<br>    {<br>      **"field": "message"**,<br>      **"in": "query"**,<br>      "message": "length must be between 15 and 2147483647"<br>    }<br>  ]<br>}</pre>     | <pre>HTTP/1.1 400 Bad Request<br>validation-exception: true<br>Content-Type: application/json<br><br>{<br>  "exception": null,<br>  "propertyViolations": [],<br>  "classViolations": [],<br>  "parameterViolations": [<br>    { <br>      "constraintType": "PARAMETER",<br>      "path": "hello.whichContinent",<br>      "message": "length must be between 5 and 2147483647",<br>      "value": "asia"<br>    },<br>    { <br>      "constraintType": "PARAMETER",<br>      "path": "hello.messageParameter",<br>      "message": "length must be between 15 and 2147483647",<br>      "value": "konnichiwa"<br>    }<br>  ],<br>  "returnValueViolations": []<br>}</pre> | <pre>HTTP/1.1 400 Bad Request<br>Content-Type: application/json<br><br>{<br>  "title": "Constraint Violation",<br>  "status": 400,<br>  "violations": [<br>    {<br>      "field": "hello.messageParameter",<br>      "message": "length must be between 15 and 2147483647"<br>    },<br>    {<br>      "field": "hello.whichContinent",<br>      "message": "length must be between 5 and 2147483647"<br>    }<br>  ]<br>}</pre> |

### `javax.validation.ValidationException` 
Thrown by Quarkus.

| quarkus-resteasy-problem | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 400 Bad Request<br>Content-Type: application/problem+json<br><br>{<br>  "status": 400,<br>  "title": "Bad Request",<br>  "detail": "Something is wrong",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 500 Internal Server Error<br>Content-Length: 49<br>validation-exception: true<br>Content-Type: text/plain;charset=UTF-8<br><br>javax.validation.ValidationException: Something is wrong</pre> |


### `javax.ws.rs.NotFoundException`
Thrown by RESTeasy.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 404 Not Found<br>Content-Type: application/problem+json<br><br>{<br>  "status": 404,<br>  "title": "Not Found",<br>  "detail": "RESTEASY003210: Could not find resource (...)", <br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 404 Not Found<br>Content-Length: 0</pre> |

### `javax.ws.rs.RedirectionException`
Thrown by Quarkus.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 301 Moved Permanently<br>Location: https://somewhere-else.com/ <br>Pragma: no-cache<br>Cache-Control: no-store<br>Content-Type: application/problem+json<br><br>{<br>  "status": 301,<br>  "title": "Moved Permanently",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 301 Moved Permanently<br>Content-Length: 0<br>Location: http://localhost:8081/new-location</pre> |

### `javax.ws.rs.WebApplicationException`
Thrown by Quarkus/JaxRS.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 409 Conflict<br>Content-Type: application/problem+json<br><br>{<br>  "status": 409,<br>  "title": "Conflict",<br>  "detail": "This is custom message",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 409 Conflict<br>Content-Length: 0</pre> | 

### `io.quarkus.security.AuthenticationFailedException` / `io.quarkus.security.AuthenticationCompletionExceptionMapper` / `io.quarkus.security.UnauthorizedException` 
Thrown by Quarkus if JWT token is missing or invalid.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 401 Unauthorized<br>www-authenticate: Bearer<br>Content-Type: application/problem+json<br><br>{<br>  "status": 401,<br>  "title": "Unauthorized",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 401 Unauthorized<br>www-authenticate: Bearer {token}<br>Content-Length: 0</pre> |

### `io.quarkus.security.ForbiddenException`
Thrown by Quarkus when `@RolesAllowed` not satisfied.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 403 Forbidden<br>Content-Type: application/problem+json<br><br>{<br>  "status": 403,<br>  "title": "Forbidden",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 403 Forbidden<br>Content-Length: 0</pre> |

### `com.tietoevry.quarkus.resteasy.problem.HttpProblem`
Example:
```java
throw HttpProblem.builder()
    .withType(URI.create("/business-problem"))
    .withStatus(Status.CONFLICT)
    .withTitle("Business Conflict")
    .withDetail("Some business conflict has happened")
    .withInstance(URI.create("/problem/special-case"))
    .withHeader("X-Custom-Header", "rfc7807-by-example")    
    .with("custom_property", 123)    
    .build();                    
```
| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 409 Conflict<br>X-Custom-Header: rfc7807-by-example<br>Content-Type: application/problem+json<br><br>{<br>  "type": "/business-problem",<br>  "status": 409,<br>  "title": "Business Problem",<br>  "detail": "Some business conflict has happened",<br>  "instance": "/problem/special-case",<br>  "custom_property": 123<br>}</pre> | not supported, http 500 |

### `org.zalando.problem.Problem`
Example:
```java
throw Problem.builder()
    .withType(URI.create("/business-problem"))
    .withStatus(Status.CONFLICT)
    .withTitle("Business Conflict")
    .withDetail("Some business conflict has happened")
    .withInstance(URI.create("/problem/special-case"))
    .with("custom_property", 123)    
    .build();
```
| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 409 Conflict<br>Content-Type: application/problem+json<br><br>{<br>  "type": "/business-problem",<br>  "status": 409,<br>  "title": "Business Problem",<br>  "detail": "Some business conflict has happened",<br>  "instance": "/problem/special-case",<br>  "custom_property": 123<br>}</pre>     | not supported, http 500 |


### `java.lang.Throwable`
Finally top-level exception mapper for all other exceptions throw by user or Quarkus.

| quarkus-resteasy-problem     | quarkus-resteasy-jackson |
|-----------------------------------------------|-----------------------------|
| <pre>HTTP/1.1 500 Internal Server Error<br>Content-Type: application/problem+json<br><br>{<br>  "status": 500,<br>  "title": "Internal Server Error",<br>  "instance": "/resource"<br>}</pre> | <pre>HTTP/1.1 500 Internal Server Error<br>content-type: text/html; charset=utf-8<br><br>&lt;html lang="en"&gt;<br>&lt;head&gt;<br>  &lt;title&gt;Internal Server Error - Error handling ebcf54c0-1c84-4eb6-aa28-d62809a0577c-3, org.jboss.resteasy.spi.UnhandledException: (...)&lt;/title&gt;<br>&lt;/head&gt;<br>&lt;body&gt;<br>  (...) whole stack trace (...)<br>&lt;body&gt;</pre> |

***

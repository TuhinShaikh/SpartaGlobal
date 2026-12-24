# HTTP, JSON, and REST APIs

## HTTP

HTTP is a request/response protocol. A request can contain a method, URI, headers, and body; a response can contain a status code, headers, and body.

HTTP is stateless: each request is handled independently. An application can use cookies or another mechanism to keep state between requests.

Common methods:

- `GET` — retrieve
- `POST` — submit or create
- `PUT` — replace
- `PATCH` — partially update
- `DELETE` — remove

Status classes: `1xx` informational, `2xx` successful, `3xx` redirection, `4xx` client error, `5xx` server error. HTTPS is HTTP protected by TLS while data is in transit.

## JSON and REST

JSON represents structured data as text. Values can be strings, numbers, booleans, `null`, arrays, or objects, and can be nested. UTF-8 is a common encoding.

REST is an API design style, not a protocol or another name for CRUD. A REST-style API exposes resources through URIs and uses HTTP methods and status codes. JSON is a common format for the data.

CRUD means Create, Read, Update, Delete. OpenAPI describes paths, operations, parameters, and request/response formats. The class notes mention `curl` and Postman for requests, and Swagger tools for exploring OpenAPI.

![HTTP request and response](figures/http-request-response.svg)

*Source: Week 1 web/API preview notes.*

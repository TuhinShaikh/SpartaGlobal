# Week 2 — HTTP, JSON, and REST APIs

## Learning objectives

- Describe an HTTP request and response.
- Identify common HTTP method and status-code categories.
- Explain the roles of JSON and REST.

## Key concepts

- HTTP is an application-layer request/response protocol.
- JSON represents structured values as text.
- REST is an architectural style for APIs, not a protocol.

## Detailed notes

- HTTP is stateless: requests are handled independently; applications may use cookies or other mechanisms to maintain state.
- A request includes a method, URI, headers, and sometimes a body. A response includes a status code, headers, and sometimes a body.
- Common methods: `GET` retrieve, `POST` submit/create, `PUT` replace, `PATCH` partially update, `DELETE` remove. Exact semantics depend on API design.
- Status classes: `1xx` informational, `2xx` successful, `3xx` redirection, `4xx` client error, `5xx` server error.
- HTTPS is HTTP secured using TLS, protecting data in transit.
- JSON values include strings, numbers, booleans, `null`, arrays, and objects. They can be nested; UTF-8 is a common transport encoding.
- A REST-style API exposes resources through URIs and uses HTTP methods/status codes. JSON is a common request/response format.
- CRUD means Create, Read, Update, Delete. OpenAPI describes paths, operations, parameters, and request/response formats. The source notes mention `curl`, Postman, and Swagger tools for API exploration.

## Equations and units

Not applicable.

## Worked examples

In a typical request/response exchange, a client sends an HTTP method and URI; the server responds with a status code and may include a body. The source does not specify a particular endpoint or response value.

## Diagrams

![HTTP request and response](figures/http-request-response.svg)

Caption: Generated schematic showing the request/response fields described in the course notes.

## Common mistakes / assumptions

- REST is not interchangeable with HTTP or CRUD.
- HTTP statelessness does not prevent an application from maintaining session state using another mechanism.
- The exact relationship between a CRUD operation and HTTP method depends on API design.

## Quick revision summary

HTTP transports requests and responses, JSON represents data, and REST describes an API style commonly implemented over HTTP.

## Self-test questions

1. What fields can an HTTP request contain?
2. Which status-code class represents client errors?
3. What does JSON represent?
4. Why is REST not a protocol?

## Sources

Summarized from the original Week 1 notes' “Web and API concepts (preview)” section; assigned to Week 2 per the user's grouping. The source notes were removed as requested.

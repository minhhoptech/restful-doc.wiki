## Understanding REST
## Principles of REST
Use HTTP methods to map CRUD (create, retrieve, update, delete) operations to HTTP requests.

## HTTP methods
### GET
All resources in REST are entities. They can be independent like:

`GET /api/v3/companies`

`GET /api/v3/companies/:id`

There are also dependent entities, that rely on their parent models:

`GET /api/v3/companies/:id/bases`

The above examples show that GET implies getting the entity you request. It is idempotent which means receiving identical data while performing the same requests. A successful request returns an entity representation combined with status code 200 (OK). If there is an error you will get back code 404 (Not Found), 400 (Bad Request) or 5xx (Server Error).

### POST
Request that the resource at the URI do something with the provided entity. Often POST is used to create a new entity

`POST /api/v3/companies`

When creating a new entity you set parameters in the request body, example:

### PUT
### DELETE
## HTTP status codes
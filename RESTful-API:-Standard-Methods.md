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
Request that the resource at the URI do something with the provided entity. Often POST is used to create a new entity. Response HTTP Status Code should be `201`

`POST /api/v3/companies`

The POST request is not idempotent, which means that if you send the same data in the repeat request, it will create an entity duplicate but with a different identifier.

### PUT
It is used to update entities. When you send it the request body should contain updated entity data it refers to.

`PUT /api/v3/companies/:id`

### DELETE
Request that a resource be removed

`DELETE /api/v3/companies/:id`

If the removal is successful it returns `204 (No Content)` without the response body
***
Following table illustrates how a certain operation would intuitively map to an operation and a HTTP verb.

| HTTP Verb        | Method           | Description  |
| ------------- |:-------------:| -----:|
| `GET`    | `list` | Used to retrieve list of resources with pagination |
| `GET`      | `show`      |   Used to retrieve specific resource |
| `POST` | `save`     |  Used to create a new instance of an object |
| `PUT` | `update`     |  Used to update an object |
| `DELETE` | `delete`     |  Used to remove an object |

***

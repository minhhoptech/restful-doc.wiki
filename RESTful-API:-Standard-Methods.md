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
Following table illustrates how a certain operation would intuitively map to HTTP status code and a HTTP verb.

| HTTP Verb        | Method           | HTTP status code| Description  |
| ------------- |:-------------:|:-----|:-----|
| `GET`    | `list` | `200 OK` | Used to retrieve list of resources with pagination |
| `GET`      | `show`      | `200 OK` |   Used to retrieve specific resource |
| `POST` | `save`     | `201 CREATED` | Used to create a new instance of an object |
| `PUT` | `update`     | `200 OK`  | Used to update an object |
| `DELETE` | `delete`     |  `204 No Content` | Used to remove an object |

***
Example: ```CompanyController.java```

```java
/*
 * Copyright (c) 2017 by OPERR. Do not distribute without written approval. All rights reserved.
 */
package com.operr.base.api;

import com.operr.common.db.entity.base.Base;
import com.operr.common.db.entity.company.Company;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import javax.validation.Valid;
import java.util.List;

import static org.springframework.web.bind.annotation.RequestMethod.*;

/**
 * @version 0.1
 * @since 10/6/17
 */
@RestController
@RequestMapping(value = "/api/v3/companies")
@Slf4j
public class CompanyController {

    /**
     * Get companies based on search/sort/paging
     *
     * @param pageable current Pageable
     * @return Object of {@link ResponseEntity<Page<Company>>}
     */
    @RequestMapping(method = GET)
    public ResponseEntity<?> list(Pageable pageable)
            throws Exception {
        // todo: implement
        return new ResponseEntity<Page<Company>>(HttpStatus.OK);
    }

    /**
     * To receive a company
     *
     * @param id company id
     * @return Company Object. {@link Company}
     */
    @RequestMapping(path = "/{id}", method = GET)
    public ResponseEntity<?> show(@PathVariable long id) throws Exception {
        // todo: receive a company base on given id
        return new ResponseEntity<Company>(HttpStatus.OK);
    }

    /**
     * To create new company
     *
     * @param company An resolved {@link Company}
     *                object from request body
     * @return Company Object. {@link Company}
     */
    @RequestMapping(method = POST)
    @ResponseBody
    public ResponseEntity<?> save(@Valid @RequestBody Company company) throws Exception {
        // todo: implement
        return new ResponseEntity<Company>(company, HttpStatus.CREATED);
    }


    /**
     * To update a company
     *
     * @param id company id
     * @return Company Object. {@link Company}
     */
    @RequestMapping(path = "/{id}", method = PUT)
    @ResponseBody
    public ResponseEntity<Company> update(@PathVariable long id, @Valid @RequestBody Company company) throws Exception {
        // todo: implement (update company)
        return new ResponseEntity<Company>(company, HttpStatus.OK);
    }

    /**
     * To delete a company
     *
     * @param id company id
     */
    @RequestMapping(path = "/{id}", method = DELETE)
    public ResponseEntity<?> delete(@PathVariable long id) throws Exception {
        // todo: remove company
        return new ResponseEntity<>(HttpStatus.NO_CONTENT);
    }

    /**
     * To receive bases for specific company
     *
     * @param id company id
     * @return Company Object. {@link Company}
     */
    @RequestMapping(path = "/{id}/bases", method = GET)
    public ResponseEntity<?> getBases(@PathVariable long id) throws Exception {
        // todo: here is example of dependent entities
        return new ResponseEntity<List<Base>>(HttpStatus.OK);
    }
}

```
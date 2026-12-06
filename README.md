# qa-jsonplaceholder-put-requests
# PUT Requests: Learning Project

A learning repository for practicing **PUT requests** in REST APIs.
Requests are sent in Postman against the public fake API JSONPlaceholder,
checks live in the Tests tab, and the results are captured in screenshots.

## What a PUT Request Is

**PUT** is an HTTP method for updating (replacing) a resource entirely.
Unlike POST, the request goes to a **specific resource** identified by id:

    PUT https://jsonplaceholder.typicode.com/posts/1
    Body:
    {
        "id": 1,
        "title": null,
        "body": "This is the new text of post 1!"
    }

A successful update returns **200 OK**.

## Stack

- Postman (requests, checks in the Tests tab)
- JSONPlaceholder — a public fake REST API: https://jsonplaceholder.typicode.com/

## How to Run

1. Open Postman → Import → `JSONPlaceholder.postman_collection.json`.
2. Open the "Update post" request — the body is in Body → raw → JSON.
3. Hit Send — check the result in Body, Status and Test Results.

## Test Cases

| Case                          | Request body                    | Expected               |
|-------------------------------|---------------------------------|------------------------|
| PUT /posts/1 with a body      | id: 1, title: null, new body    | 200 OK, fields echoed  |
| PUT sent again (same request) | resending the identical request | 200 OK, same response  |

## Observations

- **PUT replaces the whole resource.** I sent `title: null` — the server
  returned a post with no title. PUT does not "update a field", it replaces
  the entire resource with whatever the client sends.
- **No validation.** The server returned `200 OK` for a resource with null
  instead of a title. In a real API this should be followed by
  `400 Bad Request`. The learning API accepts everything — it is important
  to distinguish a fake stub's behavior from a real server's.
- **PUT is idempotent.** Resending the same request returned the same
  response — the resource does not change after the first update. This is
  what makes PUT different from POST, which creates a new resource on every
  call (see the qa-http-methods-get-post repository).

## Checks (Tests)

- status code is `200 OK`;
- the response contains the sent `id` and `body` fields;
- response time is under 1000 ms.

## Screenshots

<img width="3440" height="1440" alt="put-update-post png" src="https://github.com/user-attachments/assets/7d98e285-84bc-44b6-a551-66b2597b8eca" />


## License

MIT

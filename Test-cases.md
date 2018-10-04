Linked Data Templates tests
---------------------------

| Test | Condition | Expected outcome |
| --- | --- | --- |
| `GET` existing | Resource exists | `200 OK` |
| `GET` non-existing | Resource does not exist | `404 Not Found` |
| `GET` not acceptable | `Accept: foo/bar` (non-RDF media type) | `406 Not Acceptable` |
| `GET` invalid parameter | Query params `?foo=bar` (not supported by matching template) | `400 Bad Request` |
| `GET` invalid argument | Query params `?limit=bar` (wrong value type) | `400 Bad Request` |
| `POST` unsupported | `Content-Type: foo/bar` (non-RDF media type) | `415 Unsupported Media Type` |
| `POST` `Container` blank node with `$slug` to `$parent` | Resource with URI built from `$parent`/`$slug` does not exist | `200 OK` Container is created under `Location` URI and is a child of `$parent` |
| `POST` `Item` blank node with `$slug` to `$parent` | Resource with URI built from `$parent`/`$slug` does not exist | `200 OK` Item is created under `Location` URI and is a child of `$parent` |
| `POST` `Container` blank node with `$slug` to `$parent` | Resource with URI built from `$parent`/`$slug` exists | `409 Conflict`? |
| `POST` `Item` blank node with `$slug` to `$parent` | Resource with URI built from `$parent`/`$slug` exists | `409 Conflict`? |
| `PUT` | | `405 Method Not Allowed` |
| `DELETE` existing | Resource exists | `200 OK` (`204 No Content`?) and subsequent `GET` returns `404 Not Found` |
| `DELETE` non-existing | Resource does not exist | `404 Not Found` |

Graph Store Protocol tests
--------------------------
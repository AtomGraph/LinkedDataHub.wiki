Linked Data Templates tests
---------------------------

| Test | Condition | Expected outcome |
| --- | --- | --- |
| `GET` existing | Resource exists | `200 OK` |
| `GET` non-existing | Resource does not exist | `404 Not Found` |
| `GET` not acceptable | `Accept: foo/bar` (non-RDF media type) | `406 Not Acceptable` |
| `GET` invalid argument | Query params `?limit=bar` (wrong value type) | `400 Bad Request` |
| `POST` unsupported | `Content-Type: foo/bar` (non-RDF media type) | `415 Unsupported Media Type` |
| `POST` quads | Quads are appended to the dataset | `200 OK` |
| `PUT` | | `405 Method Not Allowed` |
| `DELETE` existing | Resource exists | `200 OK` (`204 No Content`?) and subsequent `GET` returns `404 Not Found` |
| `DELETE` non-existing | Resource does not exist | `404 Not Found` |

Graph Store Protocol tests
--------------------------
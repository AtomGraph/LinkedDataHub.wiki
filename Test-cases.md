|   Test                             | Expected outcome |
| -----------------------------------| ---------------- |
| `GET` existing URI resources | `200 OK` |
| `GET` non-existing URI resource | `404 Not Found` |
| `GET` existing URI resource w/ different `Accept` headers | `200 OK` with the matching `Content-Type` headers |
| `POST` URI resource | GET the URI with all the triples |
| `POST` bnode resource (with document) that a) has a type w/ `ldt:path` annotation b) has the properties required by the `ldt:path` | bnode resource skolemized into URI resource |
| `POST` bnode resource (with document) that a) has a type w/ `ldt:path` annotation b) does *not* have properties required by the `ldt:path` | `400 Bad Request` |
| `POST` resource without document | `400 Bad Request` |
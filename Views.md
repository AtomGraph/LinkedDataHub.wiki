Status: built in LinkedDataHub 6.8.0 ([#652](https://github.com/AtomGraph/LinkedDataHub/issues/652)). Earlier versions attach views to properties with `ldh:view` and `ldh:inverseView`, which 6.8.0 removes: see [Moving an ontology](#moving-an-ontology).

## What a view is

A view answers a question about the resource in focus. It is a SPARQL query in which `$about` stands for that resource, together with a way to draw the results: a table, a list, a map, a chart.

The query is free. It may follow one property or several, in either direction, over any number of steps, or count and group.

## Where a view is shown

A view names the classes it applies to:

```turtle
:ProductsFromSupplier a ldh:View ;
    dct:title "Products supplied by this supplier" ;
    spin:query :SelectProductsFromSupplier ;
    ac:mode ac:TableMode ;
    ldh:appliesTo schema:Corporation .
```

```sparql
SELECT DISTINCT ?product
WHERE { GRAPH ?graph { ?product a schema:Product ; schema:provider $about } }
```

The page of every `schema:Corporation` shows the products that company supplies.

- Several `ldh:appliesTo` mean any of the classes. A resource that has more than one of them gets the view once.
- A view for a class is a view for its subclasses.
- The views of a page are sorted by title.
- `ldh:showWhenEmpty false` hides a view whose query finds nothing.
- A view without `ldh:appliesTo` is shown only where a document places it.

`ldh:appliesTo` is the only way an ontology attaches a view, and charts are attached the same way.

## Direction is in the query

There are no forward and inverse views. The query says how the listed things relate to the page's resource:

```sparql
?order a schema:Order ; schema:customer $about .             # they point at it
$about schema:orderedItem ?item . ?item a schema:OrderItem . # it points at them
```

## What Create writes

A new instance belongs in a view when it satisfies the view's query. So the query also says what the Create button has to write, and nothing about it is declared:

| In the query, `$about` is joined to the first projected variable | Create writes |
|---|---|
| as object: `?product schema:provider $about` | the triple in the new document |
| as subject: `$about schema:orderedItem ?item` | the triple in the current document, which needs write access to it |
| both ways, in a `UNION` | the triple with `$about` as subject |
| not directly | nothing: the view has no Create button |

The class of the new instance is the one the query gives the variable. If it gives none, it is the class all current results share. If there is no such class, there is no Create button.

The last row of the table is this case:

```turtle
:OrdersShippedByShipper a ldh:View ;
    dct:title "Orders shipped by this shipper" ;
    spin:query :SelectOrdersShippedByShipper ;
    ac:mode ac:TableMode ;
    ldh:appliesTo schema:Corporation .
```

```sparql
SELECT DISTINCT ?order
WHERE { GRAPH ?graph { ?order schema:orderDelivery ?delivery . ?delivery schema:provider $about } }
```

An order reaches its shipper through a delivery. One new resource and one triple cannot make an order appear here, so the view only lists.

## Why classes and not properties

Views began as another way to draw a property with many values: in place of a long row of values, a table. Attaching the view to the property was right for that. Before 6.8.0 an ontology did it with `ldh:view` for the property's subjects and `ldh:inverseView` for its objects, and the platform found the pages through the property's `rdfs:domain` and `rdfs:range`.

Views have since become more general than one property, and the page is a matter of the class. Reaching the class through a property has costs:

- The ontology has to state a domain or range for a property it may not own, and the statement holds for every use of that property. See C5 in the [Package model](Package-model).
- A view of a property without a domain or range is shown nowhere.
- All views of a property go to all classes of its domain or range.
- Create constructs whatever is at the other end of the property, which is not always what the view lists.

Naming the class needs no statement about any other term.

## Moving an ontology

The change replaces the property form; both are never in force together. For each view, name the class that the property's range (for `ldh:inverseView`) or domain (for `ldh:view`) gave it, and drop the attachment:

```turtle
# before
schema:customer rdfs:range schema:Corporation ;
    ldh:inverseView :OrdersFromCustomer .

# after
:OrdersFromCustomer ldh:appliesTo schema:Corporation .
```

The query stays as it is. Where Create is wanted, check that the query gives the listed variable its class.

**Scenario:** Load data from a file (lookup table) that we don't want in the output. Here's what the lookup table could say; the idea is to write a mapping so that it replaces the label with the IRI.

    finance:USD skos:hiddenLabel "iso4217:USD".
    finance:USDPerShare skos:hiddenLabel "iso4217:USD / xbrli:Share".

**Feature:** Assert static data:

    GRAPH <g1> { … }
    TABLE <t1> (?col1 ?col2) { ( ) ( ) }

**Feature:** Instead of FROM / FROM NAMED

    FROM GRAPH <g1> AS <g2> <g3> DEFAULT
    FROM TABLE <t1> AS <t2>

**Scenario:** Multiple numbered sets of columns for the same thing:

````
CONSTRUCT <graphs/publications> {
  ?uri a :Paper; :author [ :name ?author; :email ?email ]
}
WHERE {
  TABLE <t1>
  {
    SELECT ?id (?author1 AS ?author) (?email1 AS ?email) { TABLE <t1> }
  } UNION {
    SELECT ?id (?author2 AS ?author) (?email2 AS ?email) { TABLE <t1> }
  } UNION {
    SELECT ?id (?author3 AS ?author) (?email3 AS ?email) { TABLE <t1> }
  }
  BIND (URI(CONCAT('pub/', ?id)) AS ?uri)
}
````

This sucks if we have 31 columns. (SQL Server has UNPIVOT for this.)

**Formalizing:**

A dataset contains a default graph, a default table, zero or more named graphs, zero or more named tables.

A CONSTRUCT block turns a table into a graph.

A WHERE block turns a graph into a table.

**See also:** Can we implement the transformations mentioned in the Tidy Data paper? http://vita.had.co.nz/papers/tidy-data.html

**Practice:** Ideally, everything happens underneath some base IRI so that we can use relative IRIs everywhere. This implies that inputs, outputs, generated entity IRIs, even the mapping itself should all have IRIs in a single namespace. Best practice to have a single project directory where everything lives, and which may be published in entirety?
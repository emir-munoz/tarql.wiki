# The Find-Next Problem

There is a relatively common task in mapping Excel sheets to RDF that cannot be easily expressed in SPARQL. I call this the "find-next problem".

## Example

Consider the following table:

```
Country | City       | Population
--------+------------+-----------
Ireland | Dublin     |     527612
        | Galway     |      75529
France  | Paris      |    2234105
UK      | London     |    8173194
        | Manchester |     502900
        | Bristol    |     428100
```

In a nice normalised table, the country should be given for each city. But here, the Country column is empty for some rows. What does it mean when the cell is empty? One can easily guess that the table is organised by country, and the author has simply omitted repeated values in the Country column. So, the country of the first two cities is "Ireland", even though it's only mentioned in the first row.

Here is a different table with the same data that exhibits a similar problem:

```
City       | Population
-----------+-----------
           |
*Ireland*  |
Dublin     |     527612
Galway     |      75529
           |
*France*   |
Paris      |    2234105
           |
*UK*       |
London     |    8173194
Manchester |     502900
Bristol    |     428100
```

This table is even further away from an easy-to-use normal form. Here, the country is actually given *inside* the city column. A human should be able to figure out how to interpret the table: It is divided into blocks, one per country, with empty rows between blocks. The country name is in bold in the first row of the block.

When normalising this table, one needs to write a rule that distinguishes the two kinds of rows in the City column. The country rows could be identified in a number of ways: based on (i) the preceding empty line, or (ii) the bold font, or (iii) the fact that country rows have no number in the Population column.

## Defining the problem

The find-next problem in both of these example tables manifests itself in the following way: To find the name of the country for a given city cell, one has to *go up an unknown number of rows, until one finds a cell that meets certain criteria*. In the first table, one has to go left one cell, and then up zero or more rows until one hits a non-empty cell. In the second table, one has to go up until one hits a cell that meets one of the country criteria mentioned earlier.

In other variations of the find-next problem, one may have to go down, left or right to find the matching cell.

Unfortunately, expressing this kind of thing is rather difficult in SPARQL. It *can* be done in a rather complicated way using aggregates and comparison of row numbers; the recipe can be summarised as: "For each country row X, find the smallest row number of a different country row Y that is larger than X." That gives us the country for all cities in rows between X and Y. The SPARQL for this is very verbose, repeats itself, and is not exactly intuitive.

## A solution

Here's a proposed solution. This relies on splitting the mapping execution into two phases, with some intermediate processing in between. In classic Excel2RDF, there is only one query execution: It applies a CONSTRUCT query to the spreadsheet's RDF representation, and returns an RDF graph. In this new model, there is an optional preprocessing step. The mapping author may provide an "enrichment query". This is again a SPARQL CONSTRUCT query that is applied to the spreadsheet RDF representation. The result of the enrichment query however is *added to the spreadsheet RDF representation* as additional triples. Then, the main mapping query is executed against this enriched RDF graph.

On the command line, the enrichment query could be provided with an `--enrich query.sparql` option.

## Enrichment queries and cell types

The purpose of the enrichment query is to add cell types to the spreadsheet. Here is an example enrichment query:

```
CONSTRUCT {
  ?countryCell excel:cellType "Country".
} WHERE {
  ?countryCell excel:column "A"; excel:row ?countryRow; excel:value ?country.
  FILTER (?countryRow > 1 && ?country != "")
}
```

This adds a property `excel:cellType` with the value "Country" to all non-empty cells in the first column. The first row is skipped. This matches our first example table above.

Now here comes the interesting bit. Between the two query executions -- after the enrichment triples have been added to the spreadsheet's RDF representation, but before the main mapping query is executed -- some additional processing is done by this new Excel2RDF. This processing is done in turn for every cell that has the `excel:cellType` property. The processing for each cell `C0` with type `t` works as follows:

1. Let `Ci` be `C0`
2. Add a triple `Ci excel:findNextUp C0` to the graph
3. Let `Ci` be the cell below the current `Ci`
4. If `Ci` is of type `t`, or is off the edge of the sheet, then stop.
5. Go to 2.

After this is done, do the same thing for all cells above `C0` using `excel:findNextDown`, for all cells to the right of `C0` using `excel:findNextLeft`, and for all cells to the left using `excel:findNextRight`.

Note that any typed cell has four `excel:findNextXXX` triples pointing to itself.

The result is that anywhere in the spreadsheet, if there's a typed cell anywhere straight above, then `findNextUp` points to the closest one. And equivalent for the other directions.

## Using `excel:findNextUp` and friends

Here's how to select all cities and their countries in the first example above, using the enrichment query above, and the `excel:findNextUp` triples inserted by Excel2RDF:

```
SELECT ?country ?city ?pop {
  ?cityCell excel:column "B";
    excel:row ?row;
    excel:value ?city;
    excel:right [ excel:value ?pop ];
    excel:left [ excel:findNextUp ?countryCell ].
  ?countryCell excel:cellType "Country";
    excel:value ?country.
  FILTER (?row > 1)
}
```

So, to get from the city to its country, we go one cell to the left, and then find the next country cell upwards (which might be in the same row).

Note that we didn't define cell types for the city and population cells. We could have done that too, but didn't need to.
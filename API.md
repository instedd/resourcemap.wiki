API
===

Querying a collection's sites
-----------------------------

-   
-   

### Query Parameters

Any combination of the given parameters is possible:

-   : a number indicating which page to return. The first page is 1. 50 results are returned per page.
-   : returns sites that are included in a group, given its id
-   : returns sites that were updated since the given date. For example:
-   : returns sites that match the given search. Search is performed on the name, property values and labels associated to those.

Any other query parameter filters sites by that property. For example, issuing will return sites whose 'beds' property equals 10.

If you need to filter by a property whose code has one of the query parameters mentioned above, you can prefix it with an symbol. For example:

Filtering by property allows you to perform more powerful conditions. For example:

-   : filters by the property 'beds' greater than 10
-   : filters by the property 'beds' greater or equal to 10
-   : filters by the property 'beds' less than 10
-   : filters by the property 'beds' less than or equal to 10

That is, prefixing the value with a comparison operator filters by that operator.

Any query parameter that is not a field code in the collection results in an .

Retrieving a site
-----------------

-   
-   


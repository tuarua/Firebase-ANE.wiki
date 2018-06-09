> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/firestore/query-data/queries)

### Paginate data with query cursors 

With query cursors in Cloud Firestore, you can split data returned by a query into batches according to the parameters you define in your query.

Query cursors define the start and end points for a query, allowing you to:

 - Return a subset of the data.
 - Paginate query results.

However, to define a specific range for a query, you should use the where() method described in [Simple Queries](https://github.com/tuarua/Firebase-ANE/wiki/Firestore---Perform-Simple-and-Compound-Queries#simple-queries).

#### Add a simple cursor to a query

Use the **startAt()** or **startAfter()** methods to define the start point for a query. 
**The startAt()** method includes the start point, while the **startAfter()** method excludes it.
For example, if you use **startAt(A)** in a query, it returns the entire alphabet. If you use **startAfter(A)** instead, it returns **B-Z**.

````actionscript
// Get all cities with population over one million, ordered by population.
db.collection("cities").order("population").startAt(1000);
````

Similarly, use the **endAt()** or **endBefore()** methods to define an end point for your query results.

````actionscript
// Get all cities with population less than one million, ordered by population.
db.collection("cities").order("population").endAt(1000);
````

#### Set multiple cursor conditions

To add more granularity to your cursor's start or end point, you can specify multiple conditions in the cursor clause. 
This is particularly useful if your data set includes fields where the first condition in a cursor clause would return 
multiple results. Use multiple conditions to further specify the start or end point and reduce ambiguity.

For example, in a data set containing all the cities named "Springfield" in the United States, 
there would be multiple start points for a query set to start at "Springfield":

 |`Cities`|                |
 |:---------------|:------------------------------|
 |`Name`| `State`
 |Springfield| Massachusetts
 |Springfield| Springfield
 |Springfield| Wisconsin


To start at a specific Springfield, you could add the state as a secondary condition in your cursor clause.

````actionscript
// Will return all Springfields
db.collection("cities").order("name").order("state").startAt("Springfield");

// Will return "Springfield, Missouri" and "Springfield, Wisconsin"
db.collection("cities").order("name").order("state").startAt("Springfield", "Missouri");
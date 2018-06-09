> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/firestore/query-data/queries)

### Perform simple and compound queries 

Cloud Firestore provides powerful query functionality for specifying which documents you want to retrieve from a 
collection. These queries can also be used with either **getDocument()** or **addSnapshotListener()**, as described 
in [Get Data](https://github.com/tuarua/Firebase-ANE/wiki/Firestore---Get-Data) 
and [Get Realtime Updates](https://github.com/tuarua/Firebase-ANE/wiki/Firestore---Get-Realtime-Updates).

#### Example data

To get started, write some data about cities so we can look at different ways to read it back:

````actionscript
var citiesRef:CollectionReference = db.collection("cities");
citiesRef.document("SF").setData({
    "name": "San Francisco",
    "state": "CA",
    "country": "USA",
    "capital": false,
    "population": 860000
});
citiesRef.document("LA").setData({
    "name": "Los Angeles",
    "state": "CA",
    "country": "USA",
    "capital": false,
    "population": 3900000
});
citiesRef.document("DC").setData({
    "name": "Washington D.C.",
    "country": "USA",
    "capital": true,
    "population": 680000
});
citiesRef.document("TOK").setData({
    "name": "Tokyo",
    "country": "Japan",
    "capital": true,
    "population": 9000000
});
citiesRef.document("BJ").setData({
    "name": "Beijing",
    "country": "China",
    "capital": true,
    "population": 21500000
});
````

#### Simple queries

````actionscript
// Create a reference to the cities collection
var citiesRef:CollectionReference = db.collection("cities");

// Create a query against the collection.
var query:Query = citiesRef.where("state", "==", "CA");
````

The following query returns all the capital cities:

````actionscript
// The following query returns all the capital cities:
var capitalCities:Query = db.collection("cities").where("capital", "==", true);
````

The where() method takes three parameters: a field to filter on, a comparison operation, and a value. 
The comparison can be <, <=, ==, >, or >=.

Some example filters:

````actionscript
citiesRef.where("state", "==" , "CA");
citiesRef.where("population", "<", 100000);
citiesRef.where("name", ">=", "San Francisco");
````

#### Compound queries

You can also chain multiple where() methods to create more specific queries (logical AND). 
However, to combine the equality operator (==) with a range comparison (<, <=, >, or >=), 
make sure to create a [custom index](https://firebase.google.com/docs/firestore/query-data/queries).

````actionscript
citiesRef.where("state", "==", "CO").where("name", "==", "Denver");
citiesRef.where("state", "==" ,"CA").where("population", "<", 1000000);
````
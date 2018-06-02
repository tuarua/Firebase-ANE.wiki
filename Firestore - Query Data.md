https://firebase.google.com/docs/firestore/query-data/get-data

https://tuarua.github.io/asdocs/firebaseane/firestore/index.html

### Get Data

[Example Data](https://firebase.google.com/docs/firestore/query-data/get-data#example_data)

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

[Get a Document](https://firebase.google.com/docs/firestore/query-data/get-data#get_a_documenta)

````actionscript
var docRef:DocumentReference = db.collection("cities").document("SF");
docRef.getDocument(onDocSnapshot);
function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {
    if (document.exists){

    }
}
````


[Custom objects](https://firebase.google.com/docs/firestore/query-data/get-data#custom_objects)

````actionscript
var docRef:DocumentReference = db.collection("cities").document("SF");
docRef.map(City);
docRef.getDocument(onDocSnapshot);
function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {
    if (document.exists){
        var city:City = document.data as City;
    }
}
````

[Get multiple documents from a collection](https://firebase.google.com/docs/firestore/query-data/get-data#get_multiple_documents_from_a_collection)

````actionscript
db.collection("cities").where("capital", "==", true)
.getDocuments(function (snapshot:QuerySnapshot, error:FirestoreError):void {
    if (error) {
        trace("Error getting documents: "+error);
        return;
    }
    for each (var document:DocumentSnapshot in snapshot.documents) {
        trace(document.id);
    }
});
````

[Get all documents in a collection](https://firebase.google.com/docs/firestore/query-data/get-data#get_all_documents_in_a_collection)

````actionscript
db.collection("cities").getDocuments(function (snapshot:QuerySnapshot, error:FirestoreError):void {
    if (error) {
        trace("Error getting documents: "+error);
        return;
    }
    for each (var document:DocumentSnapshot in snapshot.documents) {
        trace(document.id);
    }
});
````

### Get Realtime Updates

[Realtime Updates](https://firebase.google.com/docs/firestore/query-data/listen#top_of_page)

````actionscript
db.collection("cities").document("SF").addSnapshotListener(onDocSnapshot);
private function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {

}
````

[Events for local changes](https://firebase.google.com/docs/firestore/query-data/listen#events-local-changes)

````actionscript
db.collection("cities").document("SF").addSnapshotListener(onDocSnapshot);
private function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {
    if (error) {
        return;
    }
    if (document != null) {
        var source:String = document.metadata.hasPendingWrites ? "Local" : "Server";
        trace("data source: " + source);
    }
}
````

[Events for metadata changes](https://firebase.google.com/docs/firestore/query-data/listen#events-metadata-changes)

// Not Available

[Listen to multiple documents in a collection](https://firebase.google.com/docs/firestore/query-data/listen#listen_to_multiple_documents_in_a_collection)

// Not Available

[View changes between snapshots](https://firebase.google.com/docs/firestore/query-data/listen#view_changes_between_snapshots)

````actionscript
db.collection("cities").document("SF").addSnapshotListener(onDocSnapshot);
private function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {
    if (error) {
        return;
    }
    if (document != null) {
        for each (var diff:DocumentChange in document.documentChanges){
            if (diff.type == DocumentChangeType.ADDED){
                trace("New city")
            }
            if (diff.type == DocumentChangeType.MODIFIED){
                trace("Modified city")
            }
            if (diff.type == DocumentChangeType.REMOVED){
                trace("Removed  city")
            }
        }
    }
}
````

[Detach a listener](https://firebase.google.com/docs/firestore/query-data/listen#detach_a_listener)

````actionscript
sanFran.removeSnapshotListener(onDocSnapshot); //Important!! use a stored var for the DocumentReference
````

[Handle listen errors](https://firebase.google.com/docs/firestore/query-data/listen#handle_listen_errors)

````actionscript
db.collection("cities").document("SF").addSnapshotListener(onDocSnapshot);
private function onDocSnapshot(document:DocumentSnapshot, error:FirestoreError, realtime:Boolean):void {
    if (error) {
        trace("Error retreiving collection: " + error);
    }
}
````

### Perform Simple and Compound Queries

[Simple queries](https://firebase.google.com/docs/firestore/query-data/queries#simple_queries) 

````actionscript
// Create a reference to the cities collection
var citiesRef:CollectionReference = db.collection("cities");

// Create a query against the collection.
var query:Query = citiesRef.where("state", "==", "CA");
````

````actionscript
// The following query returns all the capital cities:
var capitalCities:Query = db.collection("cities").where("capital", "==", true);
````

````actionscript
citiesRef.where("state", "==" , "CA");
citiesRef.where("population", "<", 100000);
citiesRef.where("name", ">=", "San Francisco");
````

[Compound queries](https://firebase.google.com/docs/firestore/query-data/queries#compound_queries)

````actionscript
citiesRef.where("state", "==", "CO").where("name", "==", "Denver");
citiesRef.where("state", "==" ,"CA").where("population", "<", 1000000);
````

[Order and Limit Data](https://firebase.google.com/docs/firestore/query-data/order-limit-data#order_and_limit_data)

````actionscript
citiesRef.order("name").limit(3);
````

````actionscript
citiesRef.order("name", true).limit(3);
````

````actionscript
citiesRef.order("state").order("population", true);
````

````actionscript
citiesRef.where("population", ">", 100000).order("population").limit(2);
````


### Paginate Data

[Add a simple cursor to a query](https://firebase.google.com/docs/firestore/query-data/query-cursors#add_a_simple_cursor_to_a_query)

````actionscript
// Get all cities with population over one million, ordered by population.
db.collection("cities").order("population").startAt(1000);
````

````actionscript
// Get all cities with population less than one million, ordered by population.
db.collection("cities").order("population").endAt(1000);
````

[Use a document snapshot to define the query cursor](https://firebase.google.com/docs/firestore/query-data/query-cursors#use_a_document_snapshot_to_define_the_query_cursor)

// Not Available

[Paginate a query](https://firebase.google.com/docs/firestore/query-data/query-cursors#paginate_a_query)

// Available. Sample TODO

[Set multiple cursor conditions](https://firebase.google.com/docs/firestore/query-data/query-cursors#set_multiple_cursor_conditions)

````actionscript
// Will return all Springfields
db.collection("cities").order("name").order("state").startAt("Springfield");

// Will return "Springfield, Missouri" and "Springfield, Wisconsin"
db.collection("cities").order("name").order("state").startAt("Springfield", "Missouri");
````
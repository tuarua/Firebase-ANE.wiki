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

### Get Realtime Updates with Cloud Firestore
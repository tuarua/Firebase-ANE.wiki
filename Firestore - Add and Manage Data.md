https://firebase.google.com/docs/firestore/data-model

#### Data Model

[References](https://firebase.google.com/docs/firestore/data-model#references)

````actionscript
var alovelaceDocumentRef:DocumentReference = db.collection("users").document("alovelace")

var usersCollectionRef:CollectionReference = db.collection("users");

var aLovelaceDocumentReference:DocumentReference = db.document("users/alovelace");
````

[Subcollections](https://firebase.google.com/docs/firestore/data-model#subcollections)

````actionscript
var messageRef:DocumentReference = db.collection("rooms")
                    .document("roomA")
                    .collection("messages").document("message1");
````

#### Add Data


[Set a document](https://firebase.google.com/docs/firestore/manage-data/add-data#set_a_document)

````actionscript
db.collection("cities").document("LA").set({
    "name": "Los Angeles",
    "state": "CA",
    "country": "USA"
}, function onDocAdded(path:String, error:FirestoreError):void {
    if (error) {
        trace("Error getting documents: " + error);
    } else {
        trace("Document successfully written!");
    }
});
````

````actionscript
db.collection("cities").document("BJ").setData({"capital": true}, null, true);
````

[Add a document](https://firebase.google.com/docs/firestore/manage-data/add-data#add_a_document)

````actionscript
db.collection("cities").document("new-city-id").setData(data);
````

````actionscript
var ref: DocumentReference;
ref = db.collection("cities").addDocument({
    "name": "Tokyo",
    "country": "Japan"});
````

````actionscript
var newCityRef:DocumentReference = db.collection("cities").document();

// later...
newCityRef.setData({
    // ...
});
````

[Update a document](https://firebase.google.com/docs/firestore/manage-data/add-data#update-data)

````actionscript
var washingtonRef:DocumentReference = db.collection("cities").document("DC");
washingtonRef.updateData({"capital": true});
````

[Update fields in nested objects](https://firebase.google.com/docs/firestore/manage-data/add-data#update_fields_in_nested_objects)

````actionscript
// Create an initial document to update.
var frankDocRef:DocumentReference = db.collection("users").document("frank");
frankDocRef.setData({
    "name": "Frank",
    "favorites": {
        "food": "Pizza", "color":
                "Blue", "subject":
                "recess"
    },
    "age":12
});
````

````actionscript
 // To update age and favorite color:
db.collection("users").document("frank").updateData({
    "age":13,
    "favorites.color": "Red"
});
````

#### Transactions and Batched Writes 

Updating data with transactions 
// Not Available

[Batched writes](https://firebase.google.com/docs/firestore/manage-data/transactions#batched-writes)

````actionscript
// Get new write batch
var batch:WriteBatch = db.batch();

// Set the value of 'NYC'
var nycRef:DocumentReference = db.collection("cities").document("NYC");
batch.setData({}, nycRef);

// Update the population of 'SF'
var sfRef:DocumentReference = db.collection("cities").document("SF");
batch.updateData({"population": 1000000 }, sfRef);

// Delete the city 'LA'
var laRef:DocumentReference = db.collection("cities").document("LA");
batch.deleteDocument(laRef);

batch.commit(function(error:FirestoreError):void{

});
````

[Delete Data](https://firebase.google.com/docs/firestore/manage-data/delete-data)
````actionscript
db.collection("cities").document("DC").remove(function(path:String, error:FirestoreError):void{

});
````
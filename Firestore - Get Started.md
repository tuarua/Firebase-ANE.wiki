https://firebase.google.com/docs/firestore/quickstart

https://tuarua.github.io/asdocs/firebaseane/firestore/index.html

### Get Started

[Initialize Cloud Firestore](https://firebase.google.com/docs/firestore/quickstart#set_up_your_development_environment)

````actionscript
import com.tuarua.firebase.FirestoreANE;

private var db:FirestoreANE;

db = FirestoreANE.firestore;
````

[Add data](https://firebase.google.com/docs/firestore/quickstart#add_data)

````actionscript
// Add a new document with a generated ID
var ref:DocumentReference;
ref = db.collection("users").addDocument({
    "first": "Ada",
    "last": "Lovelace",
    "born": 1815
}, function (path:String, error:FirestoreError):void {
    if (error) {
        trace("Error adding document: " + error);
    } else {
        trace("Document added with ID: " + ref.id);
    }
});
````


[Read data](https://firebase.google.com/docs/firestore/quickstart#read_data)

````actionscript
db.collection("users").getDocuments(function (snapshot:QuerySnapshot, error:FirestoreError):void {
    if (error) {
        trace("Error getting documents: " + error);
    }else {
        for each (var document:DocumentSnapshot in snapshot.documents) {
            trace(document.id)
        }
    }
});
````
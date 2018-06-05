> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/firestore/manage-data/delete-data)

### Delete Data

To delete a document, use the **remove**() method:

````actionscript
db.collection("cities").document("DC").remove(function(path:String, error:FirestoreError):void{

});
````
https://firebase.google.com/docs/storage/ios/create-reference

[Create a Reference](https://firebase.google.com/docs/storage/ios/create-reference#create_a_reference)

````actionscript
storage = StorageANE.storage;
var storageRef:StorageReference = storage.reference();
````

````actionscript
// Create a child reference
// imagesRef now points to "images"
var imagesRef:StorageReference = storageRef.child("images");

// Child references can also take paths delimited by '/'
// spaceRef now points to "images/space.jpg"
// imagesRef still points to "images"
var spaceRef:StorageReference = storageRef.child("images/space.jpg")

// This is equivalent to creating the full reference
var storagePath:String = "\(your_firebase_storage_bucket)/images/space.jpg";
spaceRef = storage.reference(storagePath);
````

[Navigate with References](https://firebase.google.com/docs/storage/ios/create-reference#navigate_with_references)

````actionscript
// Parent allows us to move to the parent of a reference
// imagesRef now points to 'images'
var imagesRef:StorageReference = storageRef.parent();

// Root allows us to move all the way back to the top of our bucket
// rootRef now points to the root
var rootRef:StorageReference = storageRef.root();
````

````actionscript
// References can be chained together multiple times
// earthRef points to "images/earth.jpg"
var earthRef:StorageReference = spaceRef.parent().child("earth.jpg");

// nullRef is null, since the parent of root is null
var nullRef:StorageReference = spaceRef.root().parent()
````

[Reference Properties](https://firebase.google.com/docs/storage/ios/create-reference#reference_properties)

````actionscript
// Reference's path is: "images/space.jpg"
// This is analogous to a file path on disk
spaceRef.path;

// Reference's name is the last segment of the full path: "space.jpg"
// This is analogous to the file name
spaceRef.name;

// Reference's bucket is the name of the storage bucket where files are stored
spaceRef.bucket;
````
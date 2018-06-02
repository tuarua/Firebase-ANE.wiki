https://firebase.google.com/docs/storage/ios/file-metadata

[Get File Metadata](https://firebase.google.com/docs/storage/ios/file-metadata#get_file_metadata)

````actionscript
// Create reference to the file whose metadata we want to retrieve
var forestRef:StorageReference = storageRef.child("images/forest.jpg");
// Get metadata properties
forestRef.getMetadata(function (metadata:StorageMetadata, error:StorageError):void {

});
````

[Update File Metadata](https://firebase.google.com/docs/storage/ios/file-metadata#update_file_metadata)

````actionscript
// Create file metadata to update
var newMetadata:StorageMetadata = new StorageMetadata();
newMetadata.cacheControl = "public,max-age=300";
newMetadata.contentType = "image/jpeg";
storageRef.updateMetadata(newMetadata, function (error:StorageError):void {
    
});
````

[Custom Metadata](https://firebase.google.com/docs/storage/ios/file-metadata#custom_metadata)

````actionscript
newMetadata.customMetadata = {
    "location": "Yosemite, CA, USA",
    "activity": "Hiking"
};
````
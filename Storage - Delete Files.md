https://firebase.google.com/docs/storage/ios/delete-files

[Delete a File](https://firebase.google.com/docs/storage/ios/delete-files#delete_a_file)

````actionscript
// Create a reference to the file to delete
var desertRef:StorageReference = storageRef.child("desert.jpg");
desertRef.remove(function(error:StorageError):void{
    
});
````

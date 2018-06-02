https://firebase.google.com/docs/storage/ios/upload-files

[Create a Reference](https://firebase.google.com/docs/storage/ios/upload-files#create_a_reference)

````actionscript
// Create a root reference
var storageRef:StorageReference = storage.reference();

// Create a reference to "mountains.jpg"
var mountainsRef:StorageReference = storageRef.child("mountains.jpg");

// Create a reference to 'images/mountains.jpg'
var mountainImagesRef:StorageReference = storageRef.child("images/mountains.jpg");

// While the file names are the same, the references point to different files
mountainsRef.name == mountainImagesRef.name;            // true
mountainsRef.path == mountainImagesRef.path;    // false
````

[Upload Local File](https://firebase.google.com/docs/storage/ios/upload-files#upload_from_a_local_file)

````actionscript
var localFile:File = File.applicationStorageDirectory.resolvePath("local-logo.png");
// Create a reference to the file you want to upload
var riversRef:StorageReference = storageRef.child("images/rivers.jpg");

var uploadTask:UploadTask = storageRef.putFile(imageFile);
uploadTask.addEventListener(StorageEvent.TASK_COMPLETE, onUploadFileSuccess, false, 0, true);
````

[Add File Metadata](https://firebase.google.com/docs/storage/ios/upload-files#add_file_metadata)

````actionscript
// Create storage reference
var mountainsRef:StorageReference = storageRef.child("images/mountains.jpg");

// Create file metadata including the content type
var metadata:StorageMetadata = new StorageMetadata();
metadata.contentType = "image/jpeg";

// Upload file and metadata
mountainsRef.putFile(localFile, metadata);
````

[Manage Uploads](https://firebase.google.com/docs/storage/ios/upload-files#manage_uploads)
````actionscript
// Start uploading a file
var uploadTask:UploadTask = storageRef.putFile(imageFile)

// Pause the upload
uploadTask.pause();

// Resume the upload
uploadTask.resume();

// Cancel the upload
uploadTask.cancel();
````

[Monitor Upload Progress](https://firebase.google.com/docs/storage/ios/upload-files#monitor_upload_progress)

````actionscript
uploadTask.addEventListener(StorageProgressEvent.PROGRESS, onUploadProgress);
private function onUploadProgress(event:StorageProgressEvent):void {
    trace(event);
}
````
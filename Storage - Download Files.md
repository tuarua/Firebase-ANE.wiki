https://firebase.google.com/docs/storage/ios/download-files

[Create a Reference](https://firebase.google.com/docs/storage/ios/download-files#create_a_reference)

````actionscript
// Create a reference with an initial file path and name
var pathReference:StorageReference = storage.reference("images/stars.jpg");

// Create a reference from a Google Cloud Storage URI
var gsReference:StorageReference = storage.reference(null, "gs://<your-firebase-storage-bucket>/images/stars.jpg");

// Create a reference from an HTTPS URL
// Note that in the URL, characters are URL escaped!
var httpsReference:StorageReference = storage.reference(null, "https://firebasestorage.googleapis.com/b/bucket/o/images%20stars.jpg");
````

[Download in memory](https://firebase.google.com/docs/storage/ios/download-files#download_in_memory)

````actionscript
var islandRef:StorageReference = storageRef.child("images/island.jpg")
var downloadTask:DownloadTask = islandRef.getBytes(1 * 1024 * 1024);
downloadTask.addEventListener(StorageEvent.TASK_COMPLETE, onDownloadBytesSuccess, false, 0, true);
downloadTask.addEventListener(StorageErrorEvent.ERROR, onDownloadError, false, 0, true)
````

[Download to a local file](https://firebase.google.com/docs/storage/ios/download-files#download_to_a_local_file)

````actionscript
var islandRef:StorageReference = storageRef.child("images/island.jpg")
var downloadTask:DownloadTask = islandRef.getFile(File.applicationStorageDirectory.resolvePath("downloaded-logo.png"));
downloadTask.addEventListener(StorageEvent.TASK_COMPLETE, onDownloadFileSuccess, false, 0, true);
downloadTask.addEventListener(StorageErrorEvent.ERROR, onDownloadError, false, 0, true);
````

[Generate a download URL](https://firebase.google.com/docs/storage/ios/download-files#generate_a_download_url)

````actionscript
// Create a reference to the file you want to download
var starsRef:StorageReference = storageRef.child("images/stars.jpg");
starsRef.getDownloadUrl(function (url:String, error:StorageError):void {
    trace(url);
});
````

[Manage Downloads](https://firebase.google.com/docs/storage/ios/download-files#manage_downloads)
````actionscript
// Start downloading a file
var downloadTask:DownloadTask = islandRef.getFile(File.applicationStorageDirectory.resolvePath("downloaded-logo.png"));

// Pause the download
downloadTask.pause();

// Resume the download
downloadTask.resume();

// Cancel the download
downloadTask.cancel();
````

[Monitor Download Progress](https://firebase.google.com/docs/storage/ios/download-files#monitor_download_progress)

````actionscript
downloadTask.addEventListener(StorageProgressEvent.PROGRESS, onDownloadProgress);
private function onDownloadProgress(event:StorageProgressEvent):void {
    trace(event);
}
````
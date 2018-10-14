> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/ml-kit/ios/read-barcodes)

You can use ML Kit to recognize and decode barcodes.

### Configure the barcode detector

If you know which barcode formats you expect to read, you can improve the speed of the barcode detector by configuring it to only detect those formats.
For example, to detect only Aztec code and QR codes, build a `BarcodeDetectorOptions` object as in the following example:

```actionscript
var options:BarcodeDetectorOptions = new BarcodeDetectorOptions();
ViewController.swift
```

The following formats are supported:

* Code128
* Code39
* Code93
* CodaBar
* EAN13
* EAN8
* ITF
* UPCA
* UPCE
* QRCode
* PDF417
* Aztec
* DataMatrix

> Note: For a Data Matrix code to be recognized, the code must intersect the center point of the input image. Consequently, only one Data Matrix code can be recognized in an image.

### Run the barcode detector

To scan barcodes in an image, pass the image as a Bitmapdata to the `BarcodeDetector`'s `detect()` method:

1. Get an instance of CloudLandmarkDetector:
```actionscript
var vision:VisionANE = VisionANE.vision;
barcodeDetector = vision.barcodeDetector();
```
2. Create a VisionImage object using a Bitmapdata.
```actionscript
var visionImage:VisionImage = new VisionImage(bmpQr.bitmapData);
```
3. Then, pass the image to the detect() method:
```actionscript
barcodeDetector.detect(visionImage,
    function (features:Vector.<Barcode>, error:BarcodeError):void {
    if (error) {
        // ...
        return;
    }
    // ...
});
```
> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/ml-kit/recognize-landmarks)

With ML Kit's landmark recognition API, you can recognize well-known landmarks in an image.

When you pass an image to this API, you get the landmarks that were recognized in it, along with each landmark's geographic coordinates and the region of the image the landmark was found. You can use this information to automatically generate image metadata, create individualized experiences for users based on the content they share, and more.

> This is a beta release of ML Kit for Firebase. This API might be changed in backward-incompatible ways and is not subject to any SLA or deprecation policy.

#### Key capabilities

|||
|:------|:------|
|Production-ready for common use cases|<p>ML Kit comes with a set of ready-to-use APIs for common mobile use cases: recognizing text, detecting faces, identifying landmarks, scanning barcodes, and labeling images. Simply pass in data to the ML Kit library and it gives you the information you need.</p>|
|On-device or in the cloud|<p>ML Kit’s selection of APIs run on-device or in the cloud. Our on-device APIs can process your data quickly and work even when there’s no network connection. Our cloud-based APIs, on the other hand, leverage the power of Google Cloud Platform's machine learning technology to give you an even higher level of accuracy.</p>|
|Deploy custom models|<p>If ML Kit's APIs don't cover your use cases, you can always bring your own existing TensorFlow Lite models. Just upload your model to Firebase, and we'll take care of hosting and serving it to your app. ML Kit acts as an API layer to your custom model, making it simpler to run and use.</p>|

#### How does it work?

ML Kit makes it easy to apply ML techniques in your apps by bringing Google's ML technologies, such as the [Google Cloud Vision API](https://cloud.google.com/vision/), [TensorFlow Lite](https://www.tensorflow.org/mobile/tflite/), and the [Android Neural Networks API](https://developer.android.com/ndk/guides/neuralnetworks/) together in a single SDK. Whether you need the power of cloud-based processing, the real-time capabilities of mobile-optimized on-device models, or the flexibility of custom TensorFlow Lite models, ML Kit makes it possible with just a few lines of code.

##### What features are available on device or in the cloud?

|Feature|On-device|Cloud|
|:------|:------|:------|
|[Text recognition](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Text---Overview)|✓|✓|
|[Face detection](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Faces---Overview)|✓||
|[Barcode scanning](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Barcode---Overview)|✓||
|[Image labeling](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Label---Overview)|✓|✓|
|[Landmark recognition](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Landmarks---Overview)||✓|
|Custom model inference|✓||

> Use of ML Kit to access Cloud ML functionality is subject to the [Google Cloud Platform License Agreement](https://cloud.google.com/terms/) and [Service Specific Terms](https://cloud.google.com/terms/service-terms), and billed accordingly. For billing information, see the Firebase [Pricing](https://firebase.google.com/pricing) page.
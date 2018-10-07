Use machine learning in your apps to solve real-world problems.

ML Kit is a mobile SDK that brings Google's machine learning expertise to Android and iOS apps in a powerful yet easy-to-use package. Whether you're new or experienced in machine learning, you can implement the functionality you need in just a few lines of code. There's no need to have deep knowledge of neural networks or model optimization to get started. On the other hand, if you are an experienced ML developer, ML Kit provides convenient APIs that help you use your custom TensorFlow Lite models in your mobile apps.

> This is a beta release of ML Kit for Firebase. This API might be changed in backward-incompatible ways and is not subject to any SLA or deprecation policy.

### Key capabilities
|||
|:------|:------|
|Production-ready for common use cases|ML Kit comes with a set of ready-to-use APIs for common mobile use cases: recognizing text, detecting faces, identifying landmarks, scanning barcodes, and labeling images. Simply pass in data to the ML Kit library and it gives you the information you need.|
|On-device or in the cloud|ML Kit’s selection of APIs run on-device or in the cloud. Our on-device APIs can process your data quickly and work even when there’s no network connection. Our cloud-based APIs, on the other hand, leverage the power of Google Cloud Platform's machine learning technology to give you an even higher level of accuracy.|
|Deploy custom models|If ML Kit's APIs don't cover your use cases, you can always bring your own existing TensorFlow Lite models. Just upload your model to Firebase, and we'll take care of hosting and serving it to your app. ML Kit acts as an API layer to your custom model, making it simpler to run and use.|
	
	
### How does it work?

ML Kit makes it easy to apply ML techniques in your apps by bringing [Google's ML technologies, such as the Google Cloud Vision API](https://cloud.google.com/vision/), [TensorFlow Lite](https://www.tensorflow.org/mobile/tflite/) and the [Android Neural Networks API](https://developer.android.com/ndk/guides/neuralnetworks/) together in a single SDK. Whether you need the power of cloud-based processing, the real-time capabilities of mobile-optimized on-device models, or the flexibility of custom TensorFlow Lite models, ML Kit makes it possible with just a few lines of code.

#### What features are available on device or in the cloud?

| Feature |On-device| Cloud |
|:------|:------:|:------:|
| [Text recognition](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Text---Overview) |✓|✓|
| [Face detection](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Faces---Overview) |✓||
| [Barcode scanning](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Barcode---Overview) |✓||
| [Image labeling](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Label---Overview) |✓|✓|
| [Landmark recognition](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Landmarks---Overview) ||✓|
| Custom model inference |✓||

<br />

> Use of ML Kit to access Cloud ML functionality is subject to the Google Cloud Platform License Agreement and Service Specific Terms, and billed accordingly. For billing information, see the Firebase Pricing page.

### Implementation path

|||
|:------|:------|
|1. Integrate the SDK|Quickly include the SDK using AIR|
|2. Prepare input data|For example, if you're using a vision feature, capture an image from the camera and generate the necessary metadata such as image rotation, or prompt the user to select a photo from their gallery.|
|3. Apply the ML model to your data|By applying the ML model to your data, you generate insights such as the emotional state of detected faces or the objects and concepts that were recognized in the image, depending on the feature you used. Use these insights to power features in your app like photo embellishment, automatic metadata generation, or whatever else you can imagine.|
	

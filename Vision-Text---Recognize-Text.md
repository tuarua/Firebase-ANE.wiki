> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/ml-kit/ios/recognize-text)

You can use ML Kit to recognize text in images. ML Kit has both a general-purpose API suitable for recognizing text in images, such as the text of a street sign, and an API optimized for recognizing the text of documents. The general-purpose API has both on-device and cloud-based models. Document text recognition is available only as a cloud-based model. See the [overview](https://github.com/tuarua/Firebase-ANE/wiki/Vision-Text---Overview) for a comparison of the cloud and on-device models.

#### Before you begin

1. If you want to use the cloud-based model, and you have not upgraded your project to a Blaze plan, do so in the [Firebase console](https://console.firebase.google.com/). Only Blaze-level projects can use the Cloud Vision APIs.
2. In the Google Cloud Console, enable the Cloud Vision API:
   - Open the [Cloud Vision API](https://console.cloud.google.com/apis/library/vision.googleapis.com/) in the Cloud Console API library.
   - Ensure that your Firebase project is selected in the menu at the top of the page.
   - If the API is not already enabled, click **Enable**.<br/>If you want to use only the on-device model, you can skip this step.

Now you are ready to start recognizing text in images.
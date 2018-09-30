> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/ml-kit/recognize-landmarks)

With ML Kit's landmark recognition API, you can recognize well-known landmarks in an image.

When you pass an image to this API, you get the landmarks that were recognized in it, along with each landmark's geographic coordinates and the region of the image the landmark was found. You can use this information to automatically generate image metadata, create individualized experiences for users based on the content they share, and more.

> This is a beta release of ML Kit for Firebase. This API might be changed in backward-incompatible ways and is not subject to any SLA or deprecation policy.

#### Key capabilities

|||
|:------|:------|
|Recognizes well-known landmarks|<p>Get the name and geographic coordinates of natural and constructed landmarks, as well as the region of the image the landmark was found.</p><p>Try the [Cloud Vision API demo](https://cloud.google.com/vision/docs/drag-and-drop) to see what landmarks can be found in an image you provide.</p>|
|Get Google Knowledge Graph entity IDs|<p>A Knowledge Graph entity ID is a string that uniquely identifies the landmark that was recognized, and is the same ID used by the [Knowledge Graph Search API](https://developers.google.com/knowledge-graph/). You can use this string to identify an entity across languages, and independently of the formatting of the text description.</p>|
|Low-volume use free|<p>Free for first 1000 uses of this feature per month: see [Pricing](https://firebase.google.com/pricing)</p>|
> The contents of this page are based on the original [Firebase Documentation](https://firebase.google.com/docs/ml-kit/label-images)

With ML Kit's image labeling APIs, you can recognize entities in an image without having to provide any additional contextual metadata, using either an on-device API or a cloud-based API.

Image labeling gives you insight into the content of images. When you use the API, you get a list of the entities that were recognized: people, things, places, activities, and so on. Each label found comes with a score that indicates the confidence the ML model has in its relevance. With this information, you can perform tasks such as automatic metadata generation and content moderation.

> This is a beta release of ML Kit for Firebase. This API might be changed in backward-incompatible ways and is not subject to any SLA or deprecation policy.

||On-device | Cloud |
|:------|:------|:------ |
| Pricing | Free | Free for first 1000 uses of this feature per month: <br />see [Pricing](https://firebase.google.com/pricing) | 
| Label coverage| 400+ labels that cover the most commonly-found concepts in photos. See below. | 10,000+ labels in many categories. See below. <br /><br />Also, try the Cloud Vision API demo to see what labels can be found for an image you provide. |
| Knowledge Graph entity ID support| ✓ | ✓ |

#### Example on-device labels

The device-based API supports 400+ labels, such as the following examples:

| Category |Example labels|
|:------|:------|
| People |**Crowd<br />Selfie<br />Smile**|
| Activities |**Dancing<br />Eating<br />Surfing**|
| Things |**Car<br />Piano<br />Receipt**|
| Animals |**Bird<br />Cat<br />Dog**|
| Plants |**Flower<br />Fruit<br />Vegetable**|
| Places |**Beach<br />Lake<br />Mountain**|

#### Example cloud labels

The cloud-based API supports 10,000+ labels, such as the following examples:

| Category |Example labels|Category |Example labels|
|:------|:------|:------|:------|
| Arts & entertainment | **Sculpture<br />Musical Instrument<br />Dance**|Astronomical objects |**Comet<br />Galaxy<br />Star**|
| Business & industrial | **Restaurant<br />Factory<br />Airline**|Colors | **Red <br /> Green <br /> Blue** |
| Design | **Floral<br />Pattern <br />Wood Stain**| Drink | **Coffee <br /> Tea <br /> Milk** |
| Events | **Meeting<br />Picnic<br />Vacation** | Fictional characters | **Santa Claus<br />Superhero<br />Mythical creature** |
| Food | **Casserole <br /> Fruit <br />Potato chip**| Home & garden |**Laundry basket <br /> Dishwasher <br />Fountain** |
| Activities |**Wedding<br />Dancing<br /> Motorsport** | Materials | **Ceramic <br /> Textile <br /> Fiber** |	
| Media | **Newsprint <br /> Document <br /> Sign** | Modes of transport | **Aircraft<br />Motorcycle <br /> Subway** |
| Occupations | **Actor <br /> Florist <br /> Police** | Organisms | **Plant <br /> Animal <br /> Fungus** |
| Organizations | **Government <br /> Club <br /> College** | Places |**Airport<br />Mountain <br />Tent** |					
| Technology | **Robot <br /> Computer <br /> Solar panel** | Things |**Bicycle<br />Pipe<br />Doll** |

#### Google Knowledge Graph entity IDs

In addition the text description of each label that ML Kit returns, it also returns the label's Google Knowledge Graph entity ID. This ID is a string that uniquely identifies the entity represented by the label, and is the same ID used by the [Knowledge Graph Search API](https://developers.google.com/knowledge-graph/). You can use this string to identify an entity across languages, and independently of the formatting of the text description.
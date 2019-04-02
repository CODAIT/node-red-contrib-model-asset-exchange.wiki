When creating the `msg` object for your node, there are three main properties that must be considered:

* `payload`
* `details`
* `topic`

#### `predict`
The actual prediction from the model, typically a `String` should be stored in the `msg.payload` property. For models that produce multiple predictions, only include the first one here. For models that don't output `String` based predictions, store the prediction data here in whatever format it comes in from the model.

#### `details`
The full model response, which typically contains the prediction mentioned above, as well as any other predictions  and supporting metadata, should be stored in the `msg.details` object. This allows developers to access all the information they would have when working with the MAX model in a traditional setting.

#### `topic`
The name of the model should be stored in the `msg.topic` property. This allows Node-RED developers to differentiate between multiple streams of data they have in their flow. 
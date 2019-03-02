
***
Customize the README.md template text for each model node sample flow.
Replace the following placeholders:
 - `<MODEL-HOMEPAGE-URL>` e.g. `https://developer.ibm.com/exchanges/models/all/max-object-detector/`
 - `<MODEL-NODE-NAME>` e.g. `object-detector`
***

This flow uses the `<MODEL-HOMEPAGE-URL>` deep learning model from the Model Asset Exchange to localize and identify multiple objects in a single JPG/PNG image. Refer to the documentation for information about the returned message.

Install the following two modules to run this example flow:
 - [node-red-contrib-model-asset-exchange](https://www.npmjs.com/package/node-red-contrib-model-asset-exchange)
 - [node-red-contrib-browser-utils](https://www.npmjs.com/package/node-red-contrib-browser-utils)
 
 Note: The `<MODEL-NODE-NAME>` node has been pre-configured to use a hosted model evaluation instance. We recommend using your own local or cloud instance for purposes other than evaluation.
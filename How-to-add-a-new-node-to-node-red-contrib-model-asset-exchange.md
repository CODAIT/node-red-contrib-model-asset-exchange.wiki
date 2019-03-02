To contribute a new MAX microservice node to node-red-contrib-model-asset-exchange, please complete the following tasks.

### Clone this repository

   ```
   $ git clone https://github.com/CODAIT/node-red-contrib-model-asset-exchange.git
   $ cd node-red-contrib-model-asset-exchange
   ```

   > The `node-red-contrib-model-asset-exchange` directory will be referred to as `CONTRIB-HOME` in the remainder of this document.

### Download the microservice's Swagger specification for the node 
1. Open https://developer.ibm.com/exchanges/models/ in a browser.
2. Navigate to the desired model page.
3. Open the **Try the API** link.
4. Download the swagger specification from the listed URL, e.g. `http://max-object-detector.max.us-south.containers.appdomain.cloud/swagger.json` and save the swagger specification in `CONTRIB-HOME/swagger/`.
   ```
   $ curl https://max-inception-resnet-v2.max.us-south.containers.appdomain.cloud/swagger.json -o swagger/inception-resnet-v2.json
   ```

### Generate the code
We are using https://github.com/node-red/node-red-nodegen to generate node modules.
1. Install `node-red-nodegen`
   ```
   $ npm install -g node-red-nodegen
   ```

2. Generate the base code, replacing `inception-resnet-v2` with the appropriate name.

   ```
   $ node-red-nodegen swagger/inception-resnet-v2.json --module inception-resnet-v2 --name inception-resnet-v2 --category "Model Asset eXchange" --color 0bc6c0
   ```

3. Remove unnecessary artifacts from the generated directory

   ```
   $ rm inception-resnet-v2/LICENSE inception-resnet-v2/README.md inception-resnet-v2/package.json inception-resnet-v2/icons/icon.png
   ```
### Customize the code

1. Copy the CODAIT icon to the generated directory.

  ```
  $ cp object_detector/icons/* inception-resnet-v2/icons/
  ```

2. Edit `node.html`
  * Change the value of the `icon` property from `icons.png` to `max-logo.svg`.
  * Change the color from its default to `#0bc6c0`.

### Update the node-red-contrib-model-asset-exchange package.json

1. In the repository's root, edit `package.json`, and append a new child to the `nodes` property, following the existing pattern.
 
  ```
"node-red": {
   "nodes": {
     "image-caption-generator": "image-caption-generator/node.js",
     "facial-age-estimator": "facial-age-estimator/node.js",
     "facial-recognizer": "facial-recognizer/node.js",
     "object-detector": "object-detector/node.js",
     "human-pose-estimator": "human-pose-estimator/node.js",
     "audio-classifier": "audio-classifier/node.js",
     "inception-resnet-v2": "inception-resnet-v2/node.js"
   }
  ``` 

### Create test cases

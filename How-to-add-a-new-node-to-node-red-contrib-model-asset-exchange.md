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
4. Download the swagger specification from the listed URL, e.g. `http://max-object-detector.max.us-south.containers.appdomain.cloud/swagger.json`.
5. Save the swagger specification in `CONTRIB-HOME/swagger`.

### Generate the code
We are using https://github.com/node-red/node-red-nodegen to generate node modules.
1. Install `node-red-nodegen`
   ```
   $ npm install -g node-red-nodegen
   ```

### Customize the code

### Create test cases

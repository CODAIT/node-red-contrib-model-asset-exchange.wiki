Maintainers of this project can publish new nodes (or updated nodes) following these steps:

 1. Verify that the PR meets the [stated requirements](https://github.com/CODAIT/node-red-contrib-model-asset-exchange/wiki/New-node-validation-checklist). 
 2. Verify that the PR passed all [Travis-CI tests](https://travis-ci.org/CODAIT/node-red-contrib-model-asset-exchange).
 3. Merge the PR.
 4. Update the version number in `package.json`.
 5. Publish the https://www.npmjs.com/package/node-red-contrib-model-asset-exchange package.
    ```
    $ git clone https://github.com/CODAIT/node-red-contrib-model-asset-exchange.git
    $ cd node-red-contrib-model-asset-exchange
    $ git checkout master
    $ npm login
    $ npm publish
    $ npm logout
    ```
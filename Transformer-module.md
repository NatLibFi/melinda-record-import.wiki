The **module** property in profiles refers to a function with the following signature:
```js
/**
* @param {Buffer} blob - The blob represented as Node.js Buffer class
* @param {Object} parameters - Module-specific parameters
* @return {MarcRecord[]} Transformed records in JSON-format (See marc-record-js module and the toJsonObject method)
* @throws {Error} If the blob cannot be transformed
**/
function (blob, parameters) {}
```
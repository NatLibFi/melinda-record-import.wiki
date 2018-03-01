The **module** property in profiles refers to a function with the following signature:
```js
/**
* @param {Buffer} blob - The blob represented as Node.js Buffer class
* @param {Object} parameters - Module-specific parameters
* @return {MarcRecord[]} Transformed records as MARC (See marc-record-js module: https://www.npmjs.com/package/marc-record-js)
* @throws {Error} If the blob cannot be transformed
**/
function (blob, parameters) {}
```
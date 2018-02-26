The **module** property in profiles refers to a function with the following signature:
```js
/**
* @param {Buffer} blob - The blob represented as Node.js Buffer class
* @param {Object} parameters - Module-specific parameters
* @return {Record[]} Transformed records including metadata
* @throws {Error} If the blob cannot be transformed
*/

/**
 * @typedef {Object} Record
 * @property {MarcRecord} record - The record in JSON-format (See marc-record-js module and the toJsonObject method)
 * @property {Object} validationResult - Validation result as returned by the marc-record-validate module
 */
function (blob, parameters) {}
```
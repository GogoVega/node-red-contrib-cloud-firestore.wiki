The `Firestore OUT` node connects to a Cloud Firestore database and add/modify data to database for the defined path.

Below is the list and description of fields to configure for this node:

## Database

Select or add a config-node. The config-node is your database on which this node will fetch data from the specified path. [[Learn more|Config-Node]] about its role.

## Method

Below is the list and description of query methods:

### Set

Writes to the document referred to by the specified path. If the document does not yet exist, it will be created. If you provide merge or mergeFields, the provided data can be merged into the existing document. The `msg.payload` is an object of the fields and values for the document.

### Update

Updates fields in the document referred to by the specified path. The `msg.payload` is an object containing the fields and values with which to update the document. Fields can contain dots to reference nested fields within the document.

### Delete

Deletes the document referred to by the specified path.

## Collection

The path to the Collection. You can choose the `string` option to set the path statically or the `msg` option to set the path dynamically.

## Document

The path to the Document. You can choose the `string` option to set the path statically or the `msg` option to set the path dynamically.

## Merge?

Should `msg.payload` be merged into the pre-existing data? See [`options.merge`](#Message-Properties).

## Message Properties

Below are the properties of the incoming and outgoing message:

### Input

- `payload`: an object to write to the database.
- `method`: the write method to apply to the data.
- `options.merge` (boolean): Changes the behavior of the `Set` method to only replace values ​​specified in `msg.payload`. Fields omitted from the `msg.payload` remains untouched. If your input sets a field to an empty object, all nested fields are overwritten.
- `options.merge` (string array): Changes the behavior of the `Set` method to replace only the specified field paths. Any field path that is not specified is ignored and remains untouched. If your input sets a field to an empty object, any nested fields are overwritten.

[[Read more|Message-Properties]] about message properties.

## Next Step

- [[How to use Reserved Keywords|Reserved-Keywords]]
- [[Troubleshooting|Troubleshooting]]
- [[FAQ|FAQ]]
To delete or detach a record you need to get its instance before.

```javascript
const someTag = await Tag.find(1234);

await someTag.delete();
// or
someTag.detach();
```

***


> Let's call the Model as Model and the instance of that model as record.

## Detach node from tree
Detach the node from the tree by invalidating its left and right values.
```javascript
record.detach()
```

## Delete node
Delete the node with all its children.
```javascript
async record.delete(options = {})
```
Welcome to the sequelize-nested-set docs!

I'm trying to keep all functions good-documented, but if you're here you definitely need more info about the functions with examples etc.

P.S. Don't forget star this library. That stimulates me to support the library! ⭐️

# Methods

> Let's call the Model as `Model` and the instance of that model as `record`.

## Create root node
Create a root node from existing or new record.
```javascript
async Model.createRoot(record, options = {}): record
```

## Fetch root node
Get root node for selected `rootId`.
```javascript
async Model.fetchRoot(rootId = 1, options = {}): record|false
```

## Fetch tree
Get all tree nodes.
```javascript
async Model.fetchTree(depth = 0, rootId = 1, options = {}): [record]|false
```

## Fetch roots
Get all root nodes.
```javascript
async Model.fetchRoots(options = {}): [record]|false
```

## Test if node has previous sibling
```javascript
async record.hasPrevSibling(options = {}): bool
```

## Test if node has next sibling
```javascript
async record.hasNextSibling(options = {}): bool
```

## Test if node has children
```javascript
record.hasChildren(): bool
```

## Test if node has parent
```javascript
record.hasParent(): bool
```

Docs for other methods soon!
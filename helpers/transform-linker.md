Certain transforms control the position of certain other transforms. This is done by creating a dictionary of connections on scene load. A single item can control multiple
other items using the following pattern

```jsx
// set up a control item, like so:
<mesh createLink={{id: 'uniqueId', controller: true }} />

// controlled items include a translation function to determine
// how they move relative to the control item.

<mesh createLink={{id: 'uniqueId', movementMultiplier: 3 }} />
```

exports
createLinks
scanLinks
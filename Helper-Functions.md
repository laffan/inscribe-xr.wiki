## Grab

If it is nested with another <Grab> set isNested to true.

To fix specific axes:
fixed : {
x: false,
y: false,
z: false
}

To set certain limits :
limits : {
x: [-10, 10],
y: [-10, 10],
z: [-10, 10]
}

also

grabStart
grabActive
grabEnd

All return the target group object


## Transform Linker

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


## Transform Tracker

Saves the position & rotation of items just by adding the trackingKey attribute, like so : 

```jsx
<mesh trackingKey="uniqueId" /> 
```

Item position and rotation will now be saved and applied whenever the scene is loaded. 
The scene is scanned whenever TransformTracker's `scanTransforms()` function is run.

Exports
scanTransforms,
saveTransforms,
applyTransforms,

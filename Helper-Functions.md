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


Transform Linker
-------------------
Tool to link two object positions with the option for mesh swapping.
There is a control item that is tracked and triggers the movement 
of however many other meshes have the same ID.

To set up a control item add a `createLink` attribute like so:

```jsx
<mesh createLink={{id: 'uniqueId', controller: true }} />
```

The controlled items have a similar function that includes a 
multiplier to determine how they move relative to the control item.

```jsx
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

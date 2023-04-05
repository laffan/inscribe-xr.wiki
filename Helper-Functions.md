Grab.js
====
This builds off of the react-xr's <Interaction/> component and provides support for nested grabbing, limited axis grabbing and limited range grabbing.  It is the key to practically everything in here.

### Nested Grabbing
If it is nested with another <Grab> set isNested to true.

```jsx
<Grab isNested={true}>...</Grab>
```

### Fixed Axis Grabbing
To fix the grab along a particular axis, pass in a "fixed" attribute with and object declaring the axis you would like fixed set to true. 

```jsx
<Grab fixed={{ x: true, y: true }}>...</Grab>
```

### Limited Range Grabbing

Similarly, to fix the grabbing to a specific set of coordinates, pass in the upper and lower bounds of the grab.

```jsx
<Grab limits={{
    x: [-10, 10],
    y: [-10, 10],
    z: [-10, 10]
}}>...</Grab>
```

You can also use the `grabStart`, `grabActive` and `grabEnd` to trigger callbacks at different stages of the grab. Be aware the `grabActive` is fairly involved and can crash the site if not throttled properly.


TransformLinker.js
================
Tool to link two object positions with the option for mesh swapping.
There is a control item that is tracked and triggers the movement 
of however many other meshes have the same ID.

To set up a control item add a `transformLink` attribute like so:

```jsx
transformLink={{id: 'frontWallAngleLink', controller: true }}
```

The controlled items have a similar function that includes a 
multiplier to determine how they move relative to the control item.

```jsx
transformLink={{id: 'frontWallAngleLink', movementMultiplier: 15 }}
```

TransformTracker.js
=================
Saves the position & rotation of items that include the transformTrack attribute, like so : 

```jsx
<mesh transformTrack={{ key: "uniqueName" }} /> 
```

Item position and rotation will now be saved and applied whenever the scene is loaded. 
The scene is scanned whenever TransformTracker's `scanTransforms()` function is run.


GroupSwap.js
=================
Tool to swap in different group visibility depending on position. 

Give the containing group a groupSwap attribute like so
```
 groupSwap={{bounds: [{ x: 0 }, { x: -5 }], debug: false}}
```

Then run `swapGroupVisibility(group)` on the group whenever you want to determine the appropriate group for that position. Also comes with a scanGroupSwaps() to run on scene initialization that runs through the entire scene and hides appropriate groups.

### Naming Groups

The script expects child groups to have a `name--#` format, that starts at index 1. So if you have a scene with a wall you want to slide that has three different stages, you would could name the children wall--1, wall--2 and wall--3. 

#### 🚨 Gotchas

- Blender flattens collection structure on export, so you will need to capture group names using parented empties instead of collections.
- gltfjsx will also try and remove the grouping structure, so use the `--keepgroups` and `--keepnames` flags when generating jsx.

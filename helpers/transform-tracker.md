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

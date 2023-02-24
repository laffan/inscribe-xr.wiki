A template of the data structure can be found in the firebase `/functions/index.js` file, which writes the following to the user, scene, workspace, collection and document collections.

```js
const defaults = {
  scene: {
    environment: {
      hdr: "syferfontein",
      base: "default-scene",
    },
    player: {
      startState: {
        position: [0, 0, 0],
        rotation: [0, 0, 0],
      },
      currentState: {
        position: [0, 0, 0],
        rotation: [0, 0, 0],
      },
    },
    workspace: {
      state: {
        position: [0, 0, 0],
        rotation: [0, 0, 0],
      },
    },
    props: [],
  },
  workspace: {
    collections: [],
    imports: [],
    mesh: "default-workspace",
  },
  collection: {
    name: "Journal",
    documents: [],
    container: {
      mesh: "default-collection",
      state: {
        position: [0, 0, 0],
        rotation: [0, 0, 0],
      },
    },
  },
  document: {
    type: "text",
    content: "First line is title",
  },
  import: {
    type: "text",
    title: "title",
    content: "Imported text ...",
  },
  user: {
    state: {},
  },
};
```


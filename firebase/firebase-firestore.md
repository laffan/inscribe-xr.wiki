When a new user signs up, the following function is triggered.

This writes the following to the **user**, **scene**, **workspace**, **notebook** and **document** collections.  These, roughly, are:

- **user** : Contains anything directly related to the user. Player position, current scene, world prefs, logfiles, etc. 
- **world** : Top-level container for 3D scene. Keeps track of preferred world mesh, HDR and workspace, plus some basic state options.
- **workspace** : The workspace is the primary container for engagement with imported and created items. It contains imports, the editor and virtual space to keep track of everything.  Each workspace is responsible for the position of its items.
- **notebook** : a notebook is a collection of documents and media. Notebooks contain pages, each one of which is a collection of documents & imports.
- **document** : a document is a text file.
- **import** : an import is any file imported through the dashboard and saved in the storage bucket.


This template can be edited here :  `/functions/index.js`).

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
    notebooks: [],
    imports: [],
    mesh: "default-workspace",
  },
  notebook: {
    name: "Journal",
    documents: [],
    container: {
      mesh: "default-notebook",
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
  },
  user: {
    state: {},
  },
};
```


Inscribe is database agnostic, and it should be relatively easy to use with whatever DB you prefer. All db interaction happens inside `src/state-manager.js`.

# Firebase

Version 1 is built on Firebase, which requires a bit of setup. The pages in this section describe that setup.

## Firestore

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

## Storage

If using Google Cloud storage, you will need to do these two things to get it running.

### 1. Fix Resize Token Issue

1. add ResizeImages Firestore plugin and then keep it from creating new tokens for each size :

- Install Image Resize extension
- Log in to Google Cloud > Cloud Functions
- Comment out these lines : https://github.com/firebase/extensions/blob/9f8d7fd6048bcaa7b5bc505cebe2e90494359e33/storage-resize-images/functions/lib/resize-image.js#L110-L112

### 2. Fix CORS Policy Issue

- Log in to [Cloud Storage Console](https://console.cloud.google.com/storage/)
- Open up the cloud shell
- type in
  `vim cors.json`
- paste in

```bash
[
  {
    "origin": ["*"],
    "method": ["GET"],
    "maxAgeSeconds": 3600
  }
]
```

- save it and run :

```bash
#app-name-here is currently inscribe-xr.appspot.com
gsutil cors set cors.json gs://app-name-here
```

Thanks to https://thehotcode.com/firebase-gcloud-fix-cors-issues/ for this fix.
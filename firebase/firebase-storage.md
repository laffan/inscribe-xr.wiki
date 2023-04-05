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
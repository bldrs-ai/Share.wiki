# Model Storage

## In-App / OPFS

### 1) Main model storage
The model is stored as below, and there are some temporary files as we're writing it.

#### 1.1) For GitHub-sourced models
```
# while writing
<org>/<repo>/<branch>/<filename>.<ext>.<sha-hash>.temporary 
# renamed to this after GH is queried for commit
<org>/<repo>/<branch>/<filename>.<ext>.<sha-hash>.<commit-hash> 
```

### 2) Conway Load
This is the main model load that sets up the Three scene.

### 3) GLB Storage
Geometry and Material exported from Conway to GLB.

### Stored Format
```
# For GitHub sourced models
<org>/<repo>/<branch>/<filename>.<sha-hash>.<commit-hash>.glb
```

## Google Drive
TODO(pablo): Update with storage format from current PR for GDrive storage.

## Firebase
TODO
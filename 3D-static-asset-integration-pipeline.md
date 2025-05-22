3D Asset Integration Pipeline
```mermaid
flowchart LR
    A[Start] --> B[Create placeholder asset in filesystem with final filename]
    B --> C[Create mesh]
    C --> D[Merge into master file and export GLTF]
    C --> E[Separate material areas]
    E --> D
    E --> G[Add UV map]
    G --> D
    G --> I[Add textures]
    I --> D
    I --> K[Add rigging]
    K --> D
    K --> M[Add animations]
    M --> D
    D --> N[Create Pull Request including all exported files]
```

[3d-static-asset-integration-pipeline-.pdf](https://github.com/user-attachments/files/20400995/3d-static-asset-integration-pipeline-.pdf)

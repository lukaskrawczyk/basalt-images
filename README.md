# Basalt Docker images

Automatically built from [jesdga95/basalt](https://github.com/jesdga95/basalt)'s
official Dockerfile whenever a new version is released.

| Image | Contents |
|---|---|
| `ghcr.io/lukaskrawczyk/basalt:<version>` / `:latest` | official image, unmodified |
| `ghcr.io/lukaskrawczyk/basalt:<version>-ffmpeg` / `:latest-ffmpeg` | same, plus ffmpeg |

Requires an NVIDIA Blackwell GPU, driver R580 or newer and the NVIDIA Container Toolkit.

```bash
docker run -d --gpus all --ulimit memlock=-1 \
  -v ./data:/data -v ./models:/models \
  -p 127.0.0.1:8080:8080 \
  ghcr.io/lukaskrawczyk/basalt:latest --api-key YOUR_KEY
```

`/data` holds `basalt_config.json`, `/models` the `.basalt` model files.
See the Basalt README for the config format.

## Notes

- This is an unofficial community build, not affiliated with the Basalt project.
- The images contain third-party software under their own licenses (Basalt: MIT,
  NVIDIA CUDA base image, and ffmpeg from the Ubuntu repositories in the `-ffmpeg` variant).
  The MIT license in this repository covers only the build files here.
- Model files are not included and are subject to their own license (Qwen Community License).

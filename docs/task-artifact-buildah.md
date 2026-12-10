`artifact-buildah` Tekton Task
-----------------------

# Abstract

The `artifact-buildah` Task is meant to build [OCI][OCI] container images
without the requirement of a container runtime daemon like Docker daemon
using [Buildah][Buildah]. Unlike the [`buildah`](task-buildah.md) Task, the
build context is not mounted from a (PVC-backed) workspace: it is received as
a Tekton content artifact input, fetched and digest-verified by the platform
from the producing Task's artifact output. The pushed image is recorded as a
reference artifact output (marked as the SLSA attestation subject), and the
Task results contain the image name and the SHA256 image digest.

> **Important:** this Task uses the Tekton Artifacts API and requires the
> `enable-artifacts` feature gate to be set to `"true"` in the
> `feature-flags` ConfigMap.

# Usage

Please, consider the usage example below, building the source cloned by the
`artifact-git-clone` Task:

```yaml
---
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: example-artifact-build-pipeline
spec:
  tasks:
    - name: clone
      taskRef:
        name: artifact-git-clone
      params:
        - name: URL
          value: https://github.com/your-org/your-repo.git
    - name: build
      taskRef:
        name: artifact-buildah
      params:
        - name: IMAGE
          value: quay.io/your-org/your-repo:latest
      artifacts:
        inputs:
          - name: source
            from: tasks.clone.outputs.source
```

The `source` artifact input replaces the `source` workspace of the
[`buildah`](task-buildah.md) Task: no PersistentVolumeClaim is needed, the
platform materializes the build context (verifying its digest) in the
TaskRun's artifact input directory before the step runs.

In case the Container Registry requires authentication, please consider the
[Tekton Pipelines documentation][tektonPipelineAuth], or the `dockerconfig`
Workspace below.

## Workspaces

| Name         | Optional                      | Description                      |
| :------------ | :------------------------: | :--------------------------- |
| `dockerconfig` | `true` | An optional workspace with a `.docker/config.json` (or `.dockerconfigjson`) file for Buildah to access the container registry. |

## Params

| Param         | Type                       | Default                      | Description                |
| :------------ | :------------------------: | :--------------------------- | :------------------------- |
| `IMAGE` | `string` | (required) | Fully qualified container image name to be built by buildah. |
| `DOCKERFILE` | `string` | `./Dockerfile` | Path to the `Dockerfile` (or `Containerfile`) relative to the `source` artifact input. |
| `BUILD_ARGS` | `array` | `[""]` | Dockerfile build arguments, array of key=value. |
| `CONTEXT` | `string` | `.` | Path to the directory to use as context, relative to the `source` artifact input. |
| `STORAGE_DRIVER` | `string` | `vfs` | Set buildah storage driver to reflect the currrent cluster node's settings. |
| `FORMAT` | `string` | `oci` | The format of the built container, oci or docker. |
| `BUILD_EXTRA_ARGS` | `string` | `` | Extra parameters passed for the build command when building images. |
| `PUSH_EXTRA_ARGS` | `string` | `` | Extra parameters passed for the push command when pushing images. |
| `SKIP_PUSH` | `string` | `false` | Skip pushing the image to the container registry. **Note:** with artifact outputs this currently fails the Task at the artifact stage, since the declared `image` output is then not produced. |
| `TLS_VERIFY` | `string` | `true` | Sets the TLS verification flag, `true` is recommended. |
| `VERBOSE` | `string` | `false` | Turns on verbose logging, all commands executed will be printed out. |

## Results

| Result        | Description                |
| :------------ | :------------------------- |
| `IMAGE_URL` | Fully qualified image name. |
| `IMAGE_DIGEST` | SHA256 digest of the image just built. |

## Artifacts

| Direction | Name    | Type        | Description                                                                 |
| :-------- | :------ | :---------- | :-------------------------------------------------------------------------- |
| input     | `source` | `content` | Container build context, fetched and digest-verified by the platform. Bind it with `from: tasks.<producer>.outputs.source`. |
| output    | `image` | `reference` | The pushed image, recorded as uri@digest and marked as the SLSA attestation subject (`subject: true`). |

[tektonPipelineAuth]: https://tekton.dev/docs/pipelines/auth/#configuring-docker-authentication-for-docker
[Buildah]: https://github.com/containers/buildah
[OCI]: https://opencontainers.org/

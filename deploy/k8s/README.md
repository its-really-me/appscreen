# appscreen on the `wolke` k3s cluster

Plain Kustomize manifests (built into `kubectl`, no extra tools).

| | |
|---|---|
| URL | http://wolke:30090 |
| Namespace | `appscreen` |
| Image | `ghcr.io/its-really-me/appscreen:<short sha>`, public, built on every push to `main` |

## Deploy / update

```bash
kubectl apply -k deploy/k8s
kubectl -n appscreen rollout status deploy/appscreen
```

To roll out a new version: push to `main`, wait for the "Build and Publish
Docker Image" workflow, set `newTag` in `kustomization.yaml` to the new short
commit SHA, and apply again. To roll back, set the previous SHA and apply.

## Things to know

- **Projects live in the browser, not in the cluster.** Every browser keeps its
  own projects in IndexedDB, per origin (host and port). Changing the host
  name or the NodePort starts with an empty project list. Move projects with
  *Backup All / Restore Backup* or *Export Settings / Import Folder*.
- **Plain HTTP works.** The app avoids APIs that require HTTPS, such as
  `crypto.randomUUID()`.
- **No login.** Anyone who can reach `wolke:30090` can use the app. Nothing is
  stored on the server, so this is fine on a private LAN. Don't expose the
  port to the internet without auth in front of it.

# Kubernetes

Kubernetes manifests are provided as a starting point for a deployment on Kubernetes. The manifest files can be found in the folder `k8s`. The manifests were tested using Kubernetes on Docker Desktop and [ingress-nginx](https://github.com/kubernetes/ingress-nginx). Depending on your Kubernetes setup and requirements, configuration changes are required.

## Configuration

1. In `seafile-server-deployment.yaml`, configure the environments variables `spec.template.spec.containers.env`:
- `SEAFILE_URL`: The domain you intend to use for Seafile
- `HTTPS`: Set to `true` if you plan to use a HTTPS ingress

2. In `seahub-deployment.yaml`, configure the environments variables `spec.template.spec.containers.env`:
- `SEAFILE_ADMIN_EMAIL`: Username / E-Mail of the first admin user.
- `SEAFILE_ADMIN_PASSWORD`: Password of the first admin user.

3. Configure the ingress in `seafile-caddy-ingress.yaml` according to your ingress controller and requirements. Set `host` to `SEAFILE_URL`.

4. Configure the PVCs according to your storage class and requirements in `seafile-data-persistentvolumeclaim.yaml`, `seafile-mariadb-persistentvolumeclaim.yaml`, `seafile-avatars-persistentvolumeclaim.yaml` and `seafile-custom-persistentvolumeclaim.yaml`.

## Installation
Run the following command to install all manifests in the namespace `seafile`:

```
kubectl apply -f ./k8s -n seafile
```

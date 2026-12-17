# Governify production deployment

Private configuration for the UoM Governify installation at `*.uom.next.governify.io`, in namespace `governify-production`.

This repository prepares the deployment. Creating or cloning it does not deploy anything. Applying the Argo CD Application enables automatic synchronization.

## What is pinned

`production/kustomization.yaml` imports the public infrastructure base at commit
`8f0970cb5a19a73e437bb288c45d24184c08672d`.

The production overlay pins all 13 Governify images by release tag and SHA-256 digest in `production/kustomization.yaml`. Keep Reporter and its Grafana image on matching release tags. The Grafana image bundles the compliance ranking panel under `/opt/governify/plugins`, outside the persistent data volume.

MongoDB 8.0, Redis 8.2, and InfluxDB 3.9-core are also pinned by digest.

Before upgrading, add `authenticator_client_secret`, `resend_api_key`, and `resend_from_email` to the existing `governify-secrets` Secret. Use a verified Resend sender address. Notifier and Influx Reporter are internal services.

Production has its own Strimzi operator, RBAC, Kafka broker and 50 GiB storage.
Only the Strimzi 1.3.0 CRDs are shared through `argocd/strimzi-crds.yaml`, installed
once per cluster. Kafka is included in the same pinned base as the workloads.

## Production addresses

Join Backend sets `RESTRICT_ONBOARDING_PER_REPOSITORY=true` in `production/public-urls.yaml`. Multiple drafts for a repository are allowed, but only one onboarding may publish it; retries resume that original publication. The development infrastructure sets the flag to `false`.

This setting requires a Join Backend release containing the repository uniqueness index. Update the pinned Join Backend image tag and digest when that release is available. Stop existing Join workers before changing the flag. Existing duplicate publications must be resolved before enabling the index; otherwise startup fails.

| Service | URL |
| --- | --- |
| frontend | https://frontend.uom.next.governify.io |
| authenticator | https://authenticator.uom.next.governify.io |
| scope-manager | https://scope-manager.uom.next.governify.io |
| registry | https://registry.uom.next.governify.io |
| computer | https://computer.uom.next.governify.io |
| fetcher | https://fetcher.uom.next.governify.io |
| reporter | https://reporter.uom.next.governify.io |
| director | https://director.uom.next.governify.io |
| join-backend | https://join-backend.uom.next.governify.io |
| join-frontend | https://join.uom.next.governify.io |
| grafana | https://grafana.uom.next.governify.io |

Create DNS records for these names pointing to the UoM ingress controller. A wildcard DNS record for `*.uom.next.governify.io` is sufficient unless a more specific record overrides it.

The ingress lists each hostname explicitly. It uses the existing Traefik `websecure` entrypoint and ACME resolver `default`, which obtains certificates for the listed hosts. It does not request a wildcard TLS certificate.

## Cluster requirements

- The default overlay requires Traefik and its `default` certificate resolver. For standard Kubernetes, use `platform/kubernetes` with a default ingress controller and the `governify-production-tls` TLS Secret.
- The published service images support Linux amd64. The overlay selects Linux amd64 nodes.
- A default StorageClass and 135 GiB of PVC capacity are required: MongoDB 20 GiB, Redis 5 GiB, InfluxDB 50 GiB, Grafana 10 GiB, and Kafka 50 GiB.
- The namespace has its own application services, data services, persistent volumes through PVCs, and runtime Secret.
- Headlamp resources and their cluster-admin binding are omitted. Production uses the cluster's ingress controller.

## Preview without deploying

From the repository root, with kubectl installed and GitHub access:

```sh
kubectl kustomize production
```

The build fetches the pinned public base and upstream Strimzi manifests. Strimzi creates Kafka's pod and PVC.

## Prepare runtime configuration when ready

Copy `secrets.example.yaml` to `secrets.yaml` and fill every placeholder. The real file is ignored by Git; never commit credentials.

Use independent production JWT, service-client, database-token, Grafana, and administrator secrets. The two Influx token fields must contain exactly the same token. Store the filled file securely outside Git.

Register these OIDC redirect URIs with the Google OIDC application used by the production credentials:

- `https://authenticator.uom.next.governify.io/api/v1/users/oidc/callback`
- `https://scope-manager.uom.next.governify.io/api/v1/users/oidc/callback`

Configure the GitHub App for:
`https://join-backend.uom.next.governify.io/api/v1/integrations/github/callback`.

The configured GitHub App slug is `governify-next-production`. If UoM uses a separate GitHub App, update its `GITHUB_APP_SLUG` to the Join Backend patch in `production/public-urls.yaml`, and supply that app's credentials in the Secret. Ensure provider configuration also continues to support the existing development installation.

## Deploy with Argo CD when ready

1. Connect this private repository in Argo CD using a read-only deploy key or read-only GitHub credential. Keep that credential in Argo CD, outside this repository.
2. Select the actual production cluster context explicitly. If absent, apply `argocd/strimzi-crds.yaml` once per cluster and wait for its CRDs to be Established.
3. Create the production namespace and runtime Secret before applying the Application:

```sh
export PRODUCTION_CONTEXT=your-production-context
kubectl --context "$PRODUCTION_CONTEXT" create namespace governify-production --dry-run=client -o yaml | kubectl --context "$PRODUCTION_CONTEXT" apply -f -
kubectl --context "$PRODUCTION_CONTEXT" apply -f secrets.yaml
kubectl --context "$PRODUCTION_CONTEXT" apply -f argocd/governify-production.yaml
```

The Application tracks this repository's `uom-deployment` branch and `production` directory. Automatic sync, pruning, and self-healing start as soon as the Application is applied. Shared-resource detection helps catch accidental overlap with another Argo CD Application.

For standard Kubernetes, set the Application's `spec.source.path` to `platform/kubernetes`.

The existing Image Updater matches only the development Application `governify-next`; keep the new Application `governify-production` excluded.

Alternatively, after creating the namespace and Secret, deploy directly with
`kubectl --context "$PRODUCTION_CONTEXT" apply -k production` and do not apply the Argo CD Application.

## Release updates

Update each selected service's `newTag` and corresponding `digest` together in `production/kustomization.yaml`, render the manifests, and commit the change. Argo CD then applies it once the Application is installed.

Update the public base commit only deliberately. Reverting an image-pin commit restores the previous image selection; database migrations may require separate rollback work.

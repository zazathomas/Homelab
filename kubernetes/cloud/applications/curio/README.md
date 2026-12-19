# Curio

Curio runs at `https://curio.z3cyber.dev` behind the existing Cloudflare tunnel and `gateway/cf-envoy-gw`. Executable artifact previews use the separate `https://curio-render.z3cyber.dev` origin, routed only to Curio's `/r/*`, `/vendor/*`, and `/assets/*` render endpoints. The iframe sandbox remains in place; the separate origin avoids inheriting the app's CSP and cannot access the app's DOM or session cookies.

The single-instance PostgreSQL 16 cluster `databases/curio-db` stores artifact bodies, version history, and metadata on `nfs-csi`. Uploads go to a private RustFS bucket; Curio does not send artifact bodies to S3. Curio runs migrations as `curio`, then queries as `curio_app`, which can only insert and read audit records. PostgreSQL connections require encryption but do not verify the CNPG server certificate. The scheduled Barman backup runs daily at 02:45 UTC with the shared R2 store's seven-day retention. Back up the RustFS bucket separately: PostgreSQL backups only contain references to those objects.

One server and one network-isolated export worker share the `curio-export-queue` PVC. Both use UID/GID `65534`, like the other NFS-backed cloud workloads. The queue is working storage, not an artifact backup.

## Before syncing

1. In Keycloak realm `homelab`, create an OpenID Connect client named `curio`. Enable client authentication and Standard Flow, set PKCE to `S256`, and disable Direct Access Grants. Set the exact redirect URI to `https://curio.z3cyber.dev/auth/oidc/callback` and Web Origins to `https://curio.z3cyber.dev`. Keep the `email` client scope; users must have a verified email. Eligible realm users can sign in. Curio controls artifact access and grants operator access to the configured email addresses.
2. In RustFS, create the private `curio-assets` bucket and a dedicated credential. Allow `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` on `arn:aws:s3:::curio-assets/curio/assets/*` (`GetObject` also covers HEAD). Do not use the RustFS root credential. The server uses the in-cluster API at `rustfs-svc.rustfs.svc.cluster.local:9000`.
3. Create the OCI Vault secret `oci-curio-secret` as a JSON object with the following string keys. Do not commit the values.

   | Key | Value |
   | --- | --- |
   | `DB_OWNER_PASSWORD` | Unique generated password for the migration role `curio` |
   | `DB_APP_PASSWORD` | Different generated password for `curio_app` |
   | `SESSION_SECRET` | Output of `openssl rand -base64 32` |
   | `OIDC_CLIENT_SECRET` | The Keycloak client's secret |
   | `OPERATOR_EMAILS` | Comma-separated verified Keycloak email addresses |
   | `AWS_ACCESS_KEY_ID` | Dedicated RustFS access key |
   | `AWS_SECRET_ACCESS_KEY` | Dedicated RustFS secret key |

4. Confirm both `curio.z3cyber.dev` and `curio-render.z3cyber.dev` resolve through Cloudflare to the existing Gateway and are covered by its `*.z3cyber.dev` certificate. Let Curio handle login.

## Sync and verify

The cloud ApplicationSet discovers this directory. Kustomize renders the upstream Curio chart from the public OCI registry at `oci://ghcr.io/zazathomas/charts/curio`, pinned to chart version `1.0.0-main.10`. It applies `curio-values.yaml` and `workload-patches.yaml` to preserve the existing image SHA, Deployment selectors, health probes, and export queue mounts. The ConfigMap, ExternalSecrets, PostgreSQL, queue PVC, and Gateway routes remain managed by Kustomize outside the chart.

From the repository root, initialize the submodule and render:

```bash
kubectl kustomize --enable-helm kubernetes/cloud/applications/curio
```

Argo CD initializes the submodule during checkout. Sync `curio` once CNPG, Barman Cloud, External Secrets, RustFS, Envoy Gateway and `nfs-csi` are ready. For a manual apply, pipe the same render into `kubectl --context zaza-oke-cluster apply --server-side -f -`. Use the Kustomize overlay instead of installing the chart by itself.

```bash
export K=zaza-oke-cluster
kubectl --context "$K" -n databases get cluster curio-db
kubectl --context "$K" -n databases get externalsecret curio-db-owner curio-db-runtime
kubectl --context "$K" -n curio get externalsecret curio-env
kubectl --context "$K" -n curio rollout status deploy/curio --timeout=10m
kubectl --context "$K" -n curio rollout status deploy/curio-export-worker --timeout=10m
kubectl --context "$K" -n curio describe httproute curio
curl -fsS https://curio.z3cyber.dev/readyz
```

If the old `curio-render` HTTPRoute was deployed, prune it on sync (or delete it after a manual apply), then remove its Cloudflare hostname entry if present.

Sign in through Keycloak and open the previously blank React artifact URL to retest it; no republish is needed. In the Inspect drawer, confirm the render mode uses the dedicated render origin. Upload and render an image, confirm its object appears under `curio/assets/` in RustFS, and export an artifact to exercise the worker. Check `kubectl --context "$K" -n databases get backup` for a completed Curio backup after the first scheduled run. After changing Vault values, wait for the ExternalSecrets and any CNPG password changes to settle, then restart `deploy/curio`; environment variables do not refresh in running pods. Rotating `SESSION_SECRET` invalidates existing sessions.

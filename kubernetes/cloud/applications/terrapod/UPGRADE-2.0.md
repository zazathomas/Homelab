# Terrapod 2.0 upgrade record

## Target

Upgrade the cloud deployment from chart and images `1.11.1` to `2.0.1`. The deployment is managed by Kustomize with Helm chart rendering, not by a Helm release. Kustomize does not execute Helm hook ordering, so migration and bootstrap Jobs were run explicitly in order.

## Preflight and rollout on 2026-12-19

- Cluster context: `zaza-oke-cluster`.
- API, web, and listener were running `v1.11.1`, one replica each.
- PostgreSQL cluster `terrapod-db` was healthy. Manual pre-upgrade backup `terrapod-pre-2-0-20261219` completed at 13:11 UTC with backup ID `20261219T131052`.
- Local authentication was enabled. No OIDC/SAML providers or enabled policy sets were configured.
- One workspace had auto-merge enabled. The Terrapod 2.0 behavior change for no-change plans was reviewed and accepted.
- A stale queued run, `01a1740a-d8ef-71a0-adc7-50f5e27e46e2` in workspace `keycloak`, was created 2026-10-25 and had no runner Job name or namespace. It was canceled through Terrapod's supported API before the upgrade.
- The 2.0.1 chart rendered with the existing values. Kustomize rendering and Kubernetes server-side dry-run passed. The API scratch-volume patch still rendered a 5Gi `emptyDir` at `/var/lib/terrapod/tmp`.

## Upgrade actions

1. Upgraded the listener to `v2.0.1` first, as required by the 2.0 listener proof-of-possession change.
2. Confirmed no queued or executing runs remained, then scaled down the API, web, and listener during migration.
3. Ran `terrapod-migrations-1` to completion, followed by `terrapod-bootstrap-1`.
4. Applied the remaining 2.0.1 chart resources and restored all Deployments to one replica.

## Verification

- API, web, and listener are all `v2.0.1`, each `1/1 Ready`.
- The database reports migration head `7b8e9a4c2d1f`. Both migration and bootstrap Jobs completed successfully.
- The listener resumed its persisted identity, rejoined its pool after the API returned, and connected to the API event stream.
- Local authentication succeeded. An authenticated `/api/v1/workspaces` request returned HTTP 200 with two workspaces.
- `https://terrapod.z3cyber.dev/` redirected to `/workspaces` and returned HTTP 200.
- `terrapod-route` and `terrapod-webhook-route` report `Accepted=True` and `ResolvedRefs=True`.
- The stale run is canceled and no queued or executing runs remained at final verification.

## GitOps follow-up

Argo CD reports the `terrapod` Application as `OutOfSync` and `Healthy`. The live rollout used the local, uncommitted Kustomize change, and automated sync is disabled. Commit and sync the Terrapod changes before the next Argo CD reconciliation, or it may restore the old chart version. Unrelated working-tree changes were left untouched.

## References

- [Terrapod 2.0 upgrade guide](https://github.com/mattrobinsonsre/terrapod/blob/main/docs/upgrading-to-2.0.md)
- [Terrapod 2.0.1 release](https://github.com/mattrobinsonsre/terrapod/releases/tag/v2.0.1)

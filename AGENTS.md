# AGENTS.md

Homelab infrastructure as code. Kubernetes (Talos + Flux) is the primary platform; Docker on Proxmox/NixOS VMs and a RackNerd VPS covers the rest.

## Ground rules

- Never commit or push unless explicitly asked. Make the change, stage it if useful, and stop.
- Do not add explanatory comments to files in the repo. Match the existing style, which has none.
- Never put secret values in git. Secrets come from Bitwarden Secrets Manager by UUID, or SOPS for the few bootstrap secrets.
- Prefer `ghcr.io/...` images when the project publishes there. Use `mirror.iac.gg/<dockerhub path>` only for images that exist solely on Docker Hub.
- Pin images as `tag@sha256:digest`. Renovate keeps them updated.
- Keep it simple. Pick the smallest change that solves the problem, reuse existing patterns and components before inventing new ones, and don't add abstractions, wrappers, scripts, or config options that aren't needed yet. If a simpler approach has a tradeoff, mention it rather than building around it.

## Layout

| Path                                 | What                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `kubernetes/apps/<namespace>/<app>/` | Flux-managed apps, one folder per app                                                            |
| `kubernetes/cluster/`                | Core cluster components (cilium, rook-ceph, envoy-gateway, cert-manager, external-secrets, flux) |
| `kubernetes/components/`             | Reusable kustomize components: `volsync`, `postgres`, `dragonfly`, `nfs`, `authentik-proxy`      |
| `kubernetes/flux/`                   | Flux bootstrap, cluster-wide substitutions (`flux/secrets/cluster-*.yaml`)                       |
| `kubernetes/talos/`                  | Talos node config (talstomize)                                                                   |
| `docker/<stack>/`                    | Compose stacks deployed by the CD workflow via Ansible                                           |
| `docker/secret-mappings.yml`         | Env var name to Bitwarden secret UUID, per stack                                                 |
| `nixos/`                             | Flake for NixOS VMs, synced by comin                                                             |
| `terraform/`                         | OpenTofu, applied in-cluster by tofu-controller                                                  |
| `ansible/`                           | Playbooks and roles for VMs                                                                      |
| `packer/`                            | Legacy Ubuntu templates                                                                          |
| `.taskfiles/`, `Taskfile.yaml`       | `task` helpers (talos, helm, postgres, open-webui)                                               |

## Kubernetes app conventions

Each app looks like:

```
kubernetes/apps/<ns>/<app>/
  ks.yaml                 Flux Kustomization
  app/
    kustomization.yaml
    helmrelease.yaml
    source.yaml           OCIRepository for the chart
    external-secret.yaml  if it needs secrets
```

- Register new apps in `kubernetes/apps/<ns>/kustomization.yaml`.
- Every YAML doc starts with `---` and a `# yaml-language-server: $schema=...` line. Copy the schema URLs from a sibling app.
- Most apps use bjw-s `app-template` via `OCIRepository` (`oci://ghcr.io/bjw-s-labs/helm/app-template`) and `chartRef`.
- `ks.yaml` sets `targetNamespace`, `commonMetadata.labels.app.kubernetes.io/name`, `sourceRef: GitRepository/iac` in `flux-system`, and `postBuild.substitute` for component vars.
- Use `${NEW_DOMAIN}` for hostnames. Internal routes attach to `envoy-internal` in `kube-system`, section `https`.
- Persistent config uses the `volsync` component (`APP`, `VOLSYNC_CAPACITY`, `VOLSYNC_SCHEDULE`) with `existingClaim: <app>`.
  - The kopia repo is on root-squashed NFS. Keep the mover at uid 1000. For apps that run as root, set pod `securityContext.fsGroup: 1000` instead of changing the mover uid.
- Secrets: `ExternalSecret` with `secretStoreRef: {kind: ClusterSecretStore, name: bitwarden-secrets-manager}` and `remoteRef.key: "<bws uuid>"`.
- Postgres: add a user/db to the shared `pg-cluster` in `kubernetes/apps/databases/crunchy-pgo/app/postgres.yaml`, not a new PostgresCluster. PGO creates `pg-cluster-pguser-<app>` in `databases`; Reflector copies it into the app namespace via annotations applied to the live secret. No Secret manifests for this in git.

## Testing changes without committing

"Apply locally" means render with Flux and apply directly:

```sh
flux build ks <app> -n <ns> --path ./kubernetes/apps/<ns>/<app>/app | kubectl apply --server-side -f -
```

For an app whose Kustomization is not in the cluster yet, first render the parent so cluster substitutions are patched in:

```sh
flux build ks apps --path ./kubernetes/apps > apps.yaml
```

Extract the app's Kustomization from that output to a file, then:

```sh
flux build ks <app> -n <ns> --dry-run --kustomization-file <file> --path ./kubernetes/apps/<ns>/<app>/app | kubectl apply --server-side -f -
```

`-n` must match the Kustomization's namespace.

## Docker

- Each stack in `docker/<stack>/` has a `compose.yaml` or `docker-compose.yml`.
- Secrets are env vars mapped in `docker/secret-mappings.yml`; the CD workflow writes the `.env` from Bitwarden. Add new vars there by UUID.

## Linting

Pre-commit runs gitleaks, prettier, yamllint (`.yamllint.yml`), trailing whitespace and EOF fixers, no tabs, no CRLF, no smart quotes. Keep files compliant. PRs touching `kubernetes/` get a Flux diff in CI.

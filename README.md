# homeserver-dex

Dex is the central login for the k3s homeserver. Apps sign in with OIDC against `https://dex.tilheini.ch`, and Dex sends users on to GitHub. It's a wrapper Helm chart, deployed by the `dex` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd).

```
Chart.yaml       # depends on dexidp/dex (pins the version)
values.yaml      # Dex config under `dex:` (GitHub connector, clients, ingress + Let's Encrypt cert)
renovate.json    # Renovate: chart + GitHub Actions updates
.github/workflows/helm-template.yaml   # CI: renders the chart on every PR
```

## Connected apps

| App | Client ID | Secret key in `dex-secrets` | Redirect URI |
|---|---|---|---|
| Argo CD | `argocd` | `ARGOCD_CLIENT_SECRET` | `https://argocd.tilheini.ch/auth/callback` |
| Grafana | `grafana` | `GRAFANA_CLIENT_SECRET` | `https://grafana.tilheini.ch/login/generic_oauth` |

## Secrets

Secrets never go into Git. They live in the `dex-secrets` Secret in the `dex` namespace, and Dex reads them as environment variables:

| Key | What |
|---|---|
| `GITHUB_CLIENT_ID` | GitHub OAuth App client ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth App client secret |
| `ARGOCD_CLIENT_SECRET` | Random secret shared with Argo CD |

```bash
kubectl create namespace dex
```
```bash
kubectl -n dex create secret generic dex-secrets \
  --from-literal=GITHUB_CLIENT_ID=<CLIENT_ID> \
  --from-literal=GITHUB_CLIENT_SECRET=<CLIENT_SECRET> \
  --from-literal=ARGOCD_CLIENT_SECRET=$(openssl rand -hex 32)
```

The GitHub OAuth App's **Authorization callback URL** must be `https://dex.tilheini.ch/callback`.

## Adding an app

1. Add a client under `dex.config.staticClients` in `values.yaml`, with its own `secretEnv` (for example `GRAFANA_CLIENT_SECRET`) and the app's redirect URI.
2. Add that key to `dex-secrets`, then restart Dex so it picks up the new env var:
   ```bash
   kubectl -n dex patch secret dex-secrets --type merge -p '{"stringData":{"GRAFANA_CLIENT_SECRET":"'"$(openssl rand -hex 32)"'"}}'
   ```
   ```bash
   kubectl -n dex rollout restart deploy/dex
   ```
3. Configure the app with issuer `https://dex.tilheini.ch`, its client ID and the same secret. Use scopes `openid profile email` and match users by `email`.

Without a GitHub organization, Dex can't put users into groups, and any GitHub user can sign in. Each app must therefore grant access by email only.

## Check

```bash
curl -s https://dex.tilheini.ch/.well-known/openid-configuration
```

The pod should be `Running` and the certificate `READY=True`:

```bash
kubectl -n dex get pods,ingress,certificate
```

## Troubleshooting

- **Pod won't start (`CreateContainerConfigError`):** `dex-secrets` is missing or a key is misspelled. Check with `kubectl -n dex describe pod -l app.kubernetes.io/name=dex`.
- **GitHub shows "redirect_uri is not associated with this application":** the OAuth App's callback URL isn't `https://dex.tilheini.ch/callback`.
- **An app says it can't reach the issuer:** the app's pod must reach `dex.tilheini.ch` through the server's public IP. If that fails from inside the cluster, add a CoreDNS rewrite that points `dex.tilheini.ch` at Traefik.
- **Logs:** `kubectl -n dex logs deploy/dex`

## Local preview

```bash
helm dependency update
```
```bash
helm template dex . -n dex
```

Commit `Chart.lock`. `charts/*.tgz` is git-ignored.

## Upgrading

Renovate opens a pull request when a new Dex chart is out. To upgrade by hand, bump `version` under `dependencies` in `Chart.yaml`, run `helm dependency update`, then commit and push.
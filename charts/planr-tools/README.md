# planr-tools

This chart deploys the three `planr-tools` applications together:

* `newsroom-document-creator`
* `newsroom-feed`
* `newsroom-widget`

Each application is deployed as its own `Deployment`, `Service`, and `ConfigMap`, while the chart offers shared `Ingress` and `HTTPRoute` resources for path-based external access.

## Prerequisites

### Sophora credentials secret

A Kubernetes secret containing the Sophora CMS credentials is required. Create it before installing the chart:

```sh
kubectl create secret generic planr-tools-sophora-credentials \
  --from-literal=username=<your-username> \
  --from-literal=password=<your-password>
```

Expected keys:
- `username` — Sophora CMS username
- `password` — Sophora CMS password

### Path prefixes

All apps share one hostname and are routed by `exposure.path`. Apps under a path prefix also serve under it (`SERVER_SERVLET_CONTEXT_PATH`), so routes need no rewrite, and redirects and the OpenAPI documentation keep the prefix. Probes and the GCP health check are set per app and include the prefix in their paths.

## Example values.yaml

```yaml
ingress:
  enabled: true
  ingressClassName: nginx
  hosts:
    - host: planr-tools.example.com

applications:
  documentCreator:
    service:
      type: ClusterIP
    config:
      sophora:
        client:
          server-connection:
            urls: https://cms.example.com
            username: ${SOPHORA_USERNAME}
            password: ${SOPHORA_PASSWORD}

  feed:
    service:
      type: ClusterIP
    config:
      sophora:
        client:
          server-connection:
            urls: https://cms.example.com
            username: ${SOPHORA_USERNAME}
            password: ${SOPHORA_PASSWORD}

  widget:
    service:
      type: ClusterIP
    config:
      sophora:
        client:
          server-connection:
            urls: https://cms.example.com
            username: ${SOPHORA_USERNAME}
            password: ${SOPHORA_PASSWORD}

commonEnv:
  - name: SOPHORA_USERNAME
    valueFrom:
      secretKeyRef:
        name: planr-tools-sophora-credentials
        key: username
  - name: SOPHORA_PASSWORD
    valueFrom:
      secretKeyRef:
        name: planr-tools-sophora-credentials
        key: password
```

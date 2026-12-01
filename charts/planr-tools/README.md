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

All three apps share one hostname and are routed by path (`exposure.path`): `/document-creator`, `/feed` and `/` for the widget. Apps under a path prefix also serve under it: the chart sets their servlet context path (`SERVER_SERVLET_CONTEXT_PATH`) to `exposure.path`. The `Ingress` and `HTTPRoute` therefore route by plain path prefix without rewriting, and redirects and the OpenAPI documentation of each app keep the prefix. Probes and the GCP health check use the same prefix.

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

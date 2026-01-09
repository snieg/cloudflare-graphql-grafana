# Cloudflare R2 Grafana Dashboard

A working version of [cloudflare-graphql-grafana](https://github.com/kyouheicf/cloudflare-graphql-grafana) compatible with the latest version of Grafana.

## What's New

- Replaced deprecated [fifemon-graphql-datasource](https://grafana.com/grafana/plugins/fifemon-graphql-datasource/) with [retrodaredevil-wildgraphql-datasource](https://grafana.com/grafana/plugins/retrodaredevil-wildgraphql-datasource/)
- Updated for Grafana v12.3.0
- Minor dashboard fixes and improvements

## Setup Instructions

### 1. Create Kubernetes Secret

Create a secret containing your Cloudflare API token:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cloudflare-auth
  namespace: grafana
type: Opaque
stringData:
  API_BEARER_TOKEN: "XXXXXXXX"
```

### 2. Configure Environment Variables

Add the environment variables from your secret to Grafana:

```yaml
envFromSecrets:
  - name: cloudflare-auth
    optional: true
```

### 3. Install Wild GraphQL Data Source Plugin

Add the plugin to your Grafana configuration:

```yaml
plugins:
  - retrodaredevil-wildgraphql-datasource
```

### 4. Configure the Data Source

Add the Cloudflare data source configuration:

```yaml
datasources:
  - name: Cloudflare
    type: retrodaredevil-wildgraphql-datasource
    url: https://api.cloudflare.com/client/v4/graphql
    access: proxy
    isDefault: false
    jsonData:
      httpHeaderName1: 'Authorization'
    secureJsonData:
      httpHeaderValue1: "Bearer ${API_BEARER_TOKEN}"
```

### 5. Import Dashboard

Import the Cloudflare R2 GraphQL dashboard from the `dashboard/` directory.

Enter your Cloudflare Account Tag in the `Account Tag` field.

<img src="images/preview.png" alt="Cloudflare R2 Dashboard Preview">


> [!NOTE]
> **GitLab -> GitHub mirroring**
>
> This repository is maintained on GitLab.\
> If you're on GitHub, this is just a mirrored copy.\
> For any contribution, please use the GitLab source repository: https://gitlab.com/snieg/cloudflare-r2-grafana

# Cloudflare R2 Grafana Dashboard

A working version of [cloudflare-graphql-grafana](https://github.com/kyouheicf/cloudflare-graphql-grafana) compatible with the latest version of Grafana.

## What's New

- Replaced deprecated [fifemon-graphql-datasource](https://grafana.com/grafana/plugins/fifemon-graphql-datasource/) with [retrodaredevil-wildgraphql-datasource](https://grafana.com/grafana/plugins/retrodaredevil-wildgraphql-datasource/)
- Added a `Bucket` variable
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

### 6. Filter by Bucket

The `Bucket` dropdown scopes every panel to one R2 bucket. It is populated from your
account's R2 storage analytics for the selected time range, and requires Wild GraphQL
Data Source v1.5.0 or later (variable query support).

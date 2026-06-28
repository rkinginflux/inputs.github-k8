## 1. Add the secret key
```
kubectl -n $NAMESPACE create secret generic github-token --from-literal=token="ghp_xxxxxxxxxxxxxxxx" --dry-run=client -o yaml | kubectl apply -f -
```

## 2. Expose the Secret to the Telegraf Pod(s), usually as an environment variable, then reference that env var in telegraf.conf.
```
kubectl -n $NAMESPACE patch ds/telegraf-ds \
  --type='json' \
  -p='[
    {
      "op": "add",
      "path": "/spec/template/spec/containers/0/env/-",
      "value": {
        "name": "GITHUB_TOKEN",
        "valueFrom": {
          "secretKeyRef": {
            "name": "github-token",
            "key": "token"
          }
        }
      }
    }
  ]'
```

## 3. Restart to pick up the changes
```
kubectl -n $NAMESPACE rollout restart ds/telegraf-ds
```

## 4. Add the `[[inputs.github]]` plugin to your telegraf.conf 
```
[[inputs.github]]
  repositories = ["influxdata/telegraf"]
  access_token = "${GITHUB_TOKEN}"
```

Telegraf supports environment variable expansion in config files, like `"${GITHUB_TOKEN}"`. It also supports secret stores, but those use the `@{store_id:secret_name}` syntax, not Kubernetes Secret names directly. Kubernetes Secrets need to be mounted or injected into the container first. See;  https://docs.influxdata.com/telegraf/v1/configuration/





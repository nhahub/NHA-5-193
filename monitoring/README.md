# CarePoint Kubernetes Monitoring (starter manifests)

This is a separate Kubernetes implementation. It does not replace or modify
`deployment/compose.yaml`.

## Before applying

1. Confirm the EC2 host has k3s installed and `kubectl` access.
2. Change the Grafana password below before applying. Do not commit a real
   password to Git.
3. Node Exporter uses host networking and host filesystem mounts to monitor
   the Kubernetes node. Port 9100 is not exposed through a public LoadBalancer
   or NodePort, but hostPort 9100 is used on the node. Restrict it with the
   EC2 Security Group to trusted sources or remove hostPort if not required.
4. Prometheus currently scrapes itself and Node Exporter. CarePoint application
   scrape targets must be added after confirming the app's Kubernetes Services.
5. Prometheus data uses `emptyDir` in this quick starter, so it is lost if the
   Pod is replaced. Use a PersistentVolumeClaim for durable metrics.
6. Alertmanager has a valid default route but no email, Slack, Telegram or
   webhook integration. It will not send external notifications until one is
   configured.

## Create Grafana Secret

Run this interactively; replace the example with a strong password:

```bash
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=password='REPLACE_WITH_A_STRONG_PASSWORD'
```

If you apply `namespace.yaml` first, the namespace already exists; that is fine.

## Apply manifests

From the `kubernetes/monitoring` directory:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f prometheus/
kubectl apply -f node-exporter/
kubectl apply -f alertmanager/
kubectl apply -f grafana/
```

## Verify

```bash
kubectl get pods,svc,daemonset -n monitoring
kubectl get endpoints -n monitoring
kubectl logs deployment/prometheus -n monitoring
```

## Open UIs securely with port-forward

Run each in a separate terminal:

```bash
kubectl port-forward -n monitoring svc/prometheus 9090:9090
kubectl port-forward -n monitoring svc/grafana 3000:3000
kubectl port-forward -n monitoring svc/alertmanager 9093:9093
```

Then open `http://127.0.0.1:9090`, `http://127.0.0.1:3000`, or
`http://127.0.0.1:9093` on the machine running the port-forward.

## Important limitation

These manifests create the monitoring stack only. They do not deploy CarePoint
frontend/backend/database, and they do not automatically monitor the existing
Docker Compose containers on a different machine/network. For that, deploy
CarePoint into Kubernetes or establish secure, routable connectivity and add
the correct scrape targets.

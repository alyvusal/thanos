# Thanos

## [Architecture](./docs/arch.md)

## Install

### k8s

#### Install prometheus, thanos sidecar and S3 bucket config

1. Create bucket in S3
2. Install [prometheus](../prometheus-grafana/README.md) and sidecar

```bash
# So all the other Thanos components read the storage config from a config map
# https://github.com/helm/charts/issues/14335#issuecomment-499347415
kubectl create ns monitoring
kubectl create secret generic thanos-objectstorage --from-file=objstore.yml=k8s/helm/objstore.yml -n monitoring

# update access keys and bucket information in values file before deploying
helm upgrade -i -n monitoring --create-namespace \
  kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --version 65.1.0 \
  -f k8s/helm/values/kube-prometheus-stack-thanos-kind.yaml
```

- HTTP port 10902 for uploading the metrics to Object Store
- gRPC port 10901 is used by Thanos Query to query the metrics from the sidecar (metrics not older than 2 hours).

#### Install thanos components

##### via [bitnami helm chart](https://artifacthub.io/packages/helm/bitnami/thanos)

Install thanos components (compactor, query, storagegateway) (bitnami for s3 config accept only `objstore.yml` as key name)

**NOTE**: Compactor must be run as a singleton and **must not run** when manually modifying data in the bucket.

```bash
helm upgrade -i bitnami-thanos bitnami/thanos \
  -n monitoring \
  --version 15.8.0 \
  -f k8s/helm/values/bitnami-thanos.yaml
```

- Check [Deploying Thanos and Prometheus on a K8s Cluster](https://enix.io/en/blog/thanos-k8s/)
- [Configure Thanos Query to retrieve metrics from all clusters](https://enix.io/en/blog/thanos-prometheus/#configure-thanos-query-to-retrieve-metrics-from-all-clusters)

##### or via [kube-thanos](https://github.com/thanos-io/kube-thanos) ([examples](https://github.com/thanos-io/kube-thanos/tree/main/examples/all/manifests))

_Install Thanos Store:_

```bash
kubectl apply -f k8s/kube-thanos/thanos-store.yaml
```

_Install Thanos Compactor:_

```bash
```

_Install Thanos Query:_

```bash
kubectl apply -f k8s/kube-thanos/thanos-query.yaml
```

- Go to UI [http://thanos-192.168.0.100.nip.io](http://thanos-192.168.0.100.nip.io)
- Now thanos Query could be added as data sourfce to grafana as prometheus type

_Install Thanos Receiver:_

```bash
```

## Aggregating Multiple Prometheus Instances

```bash
# create multiple prometheus clusters which query only related labeled pods
# from thanos we will check endpoints
kubectl apply -f k8s/dev-prom-cluster

# create test pods with required label to be monitored by each cluster
for i in 1 2 3; do
  kubectl run team$i --image nginx -l operator.prometheus.io/name=team$i
done
```

run this query to get info

```promql
count by (prometheus) (prometheus_build_info)
```

Go to Kubernetes / Compute Resources / Cluster dashbaord and check other clusters

[Aggregating Multiple Prometheus Instances](https://enix.io/en/blog/thanos-prometheus/)

## Alerts

Use [rules from repo](https://github.com/thanos-io/thanos/tree/main/examples/alerts) to alert when thanos components has issues

## REFERENCE

- [Theory — Monitoring with Prometheus & Thanos - Part 1](https://medium.com/@dast04/theory-monitoring-with-prometheus-thanos-part-1-2-8bc500a9c6a8)
- [Theory — Monitoring with Prometheus & Thanos - Part 2](https://medium.com/@dast04/full-installation-monitoring-with-prometheus-thanos-part-2-2-fe98fcdbe448)
- [Thanos : Long-Term Storage of Prometheus Metrics](https://enix.io/en/blog/prometheus-thanos/)

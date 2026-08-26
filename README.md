# KCNA Ch.7 Lab — Cloud Native Observability on a Real Cluster

A hands-on companion to the slide deck. You'll stand up a local cluster and, in
order, exercise every concept from the chapter: probes, the metrics pipeline,
`kubectl` troubleshooting commands, Prometheus/PromQL, and metrics-driven
autoscaling.

**Time:** ~30 minutes. **Requirements:** Docker, `kubectl`, and either `kind`
or `minikube` on your own machine (this doesn't run inside the chat sandbox —
no cluster is available there).

```
manifests/
  00-namespace.yaml         observability-lab namespace
  01-app.yaml                demo app + startup/readiness/liveness probes
  02-hpa.yaml                 HorizontalPodAutoscaler (needs metrics-server)
  03-load-generator.yaml     optional pod to trigger autoscaling
  04-prometheus.yaml         minimal Prometheus scraping the app + kube-state-metrics
```

---

## 0. Create a cluster

```bash
# kind (recommended)
kind create cluster --name kcna-obs

# or minikube
minikube start
```

## 1. Deploy the sample app and watch the probes work

```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01-app.yaml
kubectl -n observability-lab get pods -w
```

Once pods show `Running` and `1/1 Ready`, inspect what actually made that
happen — this is the "Events" concept from the deck:

```bash
kubectl -n observability-lab describe pod -l app=demo-app
```

Look for `Started container demo-app` and a couple of successful probe
checks in the Events list at the bottom.

**Break it on purpose** to see readiness vs. liveness in action:

```bash
# Scale to 1 replica so the effect is obvious, then port-forward
kubectl -n observability-lab scale deployment/demo-app --replicas=1
kubectl -n observability-lab port-forward deploy/demo-app 8080:8080 &
curl -s localhost:8080/metrics | head           # see the exposed Prometheus metrics
```

## 2. Install metrics-server (powers `kubectl top` and the HPA)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# kind/minikube's self-signed kubelet certs need this patch:
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl -n kube-system rollout status deploy/metrics-server
```

Now the resource metrics API has data:

```bash
kubectl top nodes
kubectl -n observability-lab top pods
```

## 3. Install kube-state-metrics (cluster *state*, not resource usage)

```bash
kubectl apply -f https://github.com/kubernetes/kube-state-metrics/releases/latest/download/kube-state-metrics.yaml
kubectl -n kube-system rollout status deploy/kube-state-metrics
```

## 4. Deploy Prometheus and query it

```bash
kubectl apply -f manifests/04-prometheus.yaml
kubectl -n observability-lab rollout status deploy/prometheus
kubectl -n observability-lab port-forward deploy/prometheus 9090:9090
```

Open **http://localhost:9090**, go to *Graph*, and try the PromQL from the
deck:

```promql
up
sum(rate(http_requests_total[5m])) by (pod)
kube_deployment_status_replicas{deployment="demo-app"}
```

Check *Status → Targets* to confirm both scrape jobs (`kubernetes-pods`,
`kube-state-metrics`) are `UP` — this is the pull-based model from the
architecture slide made concrete.

## 5. Trigger the HPA and watch metrics drive automation

```bash
kubectl apply -f manifests/02-hpa.yaml
kubectl -n observability-lab get hpa demo-app-hpa -w
```

In another terminal, generate load and watch replicas climb:

```bash
kubectl apply -f manifests/03-load-generator.yaml
# back in the -w terminal you should see TARGETS climb and REPLICAS increase

# clean up the load once you've seen it scale
kubectl -n observability-lab delete -f manifests/03-load-generator.yaml
```

## 6. The `kubectl` troubleshooting commands from the deck

```bash
kubectl -n observability-lab logs deploy/demo-app -f          # stream logs
kubectl -n observability-lab logs <pod> -p                    # previous container instance
kubectl -n observability-lab get events --sort-by=.lastTimestamp
kubectl -n observability-lab top pods
```

## Cleanup

```bash
kind delete cluster --name kcna-obs
# or: minikube delete
```

---

### Map back to the slides

| Slide | What you just did |
|---|---|
| Probes | Startup/readiness/liveness on `demo-app`, verified via `describe pod` |
| Metrics pipeline | metrics-server → `kubectl top`; kube-state-metrics → object state |
| Prometheus architecture | `04-prometheus.yaml` pulling from pod annotations + kube-state-metrics |
| PromQL basics | Queries run in the Prometheus UI, step 4 |
| Logging & events | `kubectl logs`, `kubectl get events`, step 6 |
| Observability-driven autoscaling | `02-hpa.yaml` + load generator, step 5 |


### AUTHOR
- [Simanga Mchunu](https://www.linkedin.com/in/simanga-mchunu-7570078a/)
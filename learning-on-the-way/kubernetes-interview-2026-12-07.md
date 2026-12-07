# Kubernetes Interview Practice — 7 December 2026

## Questions and model answers

1. **What happens when a Deployment scales from 2 to 5 replicas?** The Deployment controller updates the ReplicaSet desired count; three new Pods are created and scheduled based on requests and placement constraints. They need not be evenly spread.
2. **What if worker nodes lack memory for new Pods?** Pods remain Pending when their memory requests cannot be accommodated; inspect Pod events and node allocatable resources.
3. **How do you resolve insufficient memory in production?** Use kubectl describe pod, kubectl describe node, kubectl top nodes/pods; right-size requests, investigate usage, or increase node capacity. Raising requests blindly worsens scheduling.
4. **What is OOMKilled?** A container was killed due to out-of-memory conditions, commonly exceeding its memory limit; inspect describe, previous logs, memory metrics and limits. Exit code often 137.
5. **What is CrashLoopBackOff?** Repeated container failures with increasing restart delay; inspect describe, previous logs, exit codes, configuration and probes. Not always memory-related.
6. **What does a liveness probe do?** Kubelet checks container health; repeated failure triggers restart. Wrong path/port, slow startup or an unhealthy app can cause failures; external ALB availability is not normally involved.
7. **Liveness vs readiness vs startup?** Liveness determines whether to restart; readiness determines whether Pod receives Service traffic; startup protects slow initialization and suppresses other probes until it succeeds.
8. **Five Pods Running, only three Ready: where does traffic go?** Normally only the three Ready endpoints receive new Service traffic. Check readiness events, logs and EndpointSlices.
9. **How does frontend communicate with backend in the same cluster?** Use a ClusterIP Service and DNS; same namespace: http://backend-service:8080.
10. **Can Services communicate across namespaces?** Yes, barring policies. Use backend-service.production or backend-service.production.svc.cluster.local from another namespace. Namespace is logical resource scope, not a separate network or DNS server.
11. **What is FQDN?** Fully Qualified Domain Name; example payment-service.production.svc.cluster.local.
12. **What if DNS resolves but traffic times out?** Check Service port/targetPort, selector, ready EndpointSlices, application listener and NetworkPolicies; DNS alone does not establish reachability.
13. **What are port, targetPort and nodePort?** Service port is client-facing within cluster (e.g. 80); targetPort is backend container listener (e.g. 8080); nodePort exposes a port on eligible nodes (e.g. 30080).
14. **Does NodePort work through any node?** Usually yes with externalTrafficPolicy: Cluster, network reachability and firewall rules. With Local, nodes without local endpoints do not forward to remote Pods.
15. **Worker node vs Pod?** Worker node is a machine supplying CPU/memory and running kubelet; Pod is the scheduling unit hosting one or more containers.
16. **Pod vs container; when multiple containers?** A Pod shares networking and optionally volumes among containers. Use app-plus-sidecar for tightly coupled tasks; independent microservices usually belong in separate Deployments.
17. **If one container in a Pod crashes, what restarts?** Usually that container restarts according to Pod restartPolicy, not the entire Pod.
18. **Where are probes configured?** Under spec.template.spec.containers[] in a Deployment manifest (or spec.containers[] in a Pod): readinessProbe, livenessProbe, startupProbe.
19. **Which checks can probes use?** HTTP GET, TCP socket, exec command, or gRPC (where supported); select a suitable handler for each probe.

## Practice commands
```bash
kubectl get pods -A
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE --previous
kubectl top nodes
kubectl top pods -A
kubectl describe node NODE
kubectl describe svc payment-service -n production
kubectl get endpointslices -n production
kubectl get networkpolicy -A
```

## Sample Service and probes
```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
  namespace: production
spec:
  type: NodePort
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: nginx:stable
          ports:
            - containerPort: 8080
          readinessProbe:
            tcpSocket:
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 10
```
Note: the image and listening port must agree before deploying; nginx:stable defaults to port 80, so this manifest is an illustrative configuration, not a ready-to-run deployment.

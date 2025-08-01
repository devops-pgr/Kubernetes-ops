# Kubernetes

### Create Docker Registry secrets at Namespace level

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<user name> \
  --docker-password=<password> \
  --docker-email=prashanthgr988@gmail.com \
  --namespace=jenkins-agents
```
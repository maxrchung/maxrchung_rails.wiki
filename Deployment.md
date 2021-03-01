```bash
# Build Docker image. Note that `.dockerignore` ignores the `.git` files to reduce space.
docker build -t maxrchung/maxrchung-rails .

# Push image to DockerHub
docker push maxrchung/maxrchung-rails

# Get Kubernetes contexts
kubectl config get-contexts 

# Deploy Helm chart
helm install maxrchung-rails .

# Set hostpath https://stackoverflow.com/questions/31995584/kubernetes-volume-hostpath
```
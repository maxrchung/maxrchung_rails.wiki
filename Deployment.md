1. Build image. Note that `.dockerignore` ignores the `.git` files to reduce space.

```
docker build -t maxrchung/maxrchung-rails .
```

2. Push image

```
docker push maxrchung/maxrchung-rails
```

3. Helm deploy

```
helm install maxrchung-rails .
```
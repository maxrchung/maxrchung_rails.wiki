Build image. Note that `.dockerignore` ignores the `.git` files to reduce space.

```
docker build -t maxrchung/maxrchung-rails .
```

Push image

```
docker push maxrchung/maxrchung-rails
```

Helm deploy

```
helm install maxrchung-rails .
```
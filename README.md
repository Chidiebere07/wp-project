# WordPress on Docker and Kubernetes

A small project that runs **WordPress**, a **MySQL** database and **phpMyAdmin** together.
It is run in two ways: with **Docker Compose**, and on **Kubernetes** with 3 WordPress replicas.

## How it works

| Piece | Image | Job |
|---|---|---|
| WordPress | `chidi07/mywordpress:1.0` (built from `wordpress/Dockerfile`) | The website (PHP + Apache + WordPress) |
| MySQL | `chidi07/mydb:1.0` (built from `db/Dockerfile`) | The database |
| phpMyAdmin | `phpmyadmin:5` (ready-made) | A page to look inside the database |

- On **Docker**, Compose puts the three containers on one network, so WordPress finds the database by the name `db`.
- On **Kubernetes**, each piece has a Deployment and a Service. The Service named `db` gives WordPress the same address.
- WordPress runs as **3 pods**. The database and phpMyAdmin run as 1 each, because three separate databases would hold different data.

## Project files

```
wordpress/
  Dockerfile        WordPress image (starts FROM the official image)
  uploads.ini       PHP setting copied into the image
db/
  Dockerfile        MySQL image (starts FROM the official image)
  my.cnf            MySQL setting copied into the image
docker-compose.yml  Runs all three on Docker
k8s.yaml            Kubernetes manifest (Deployments and Services)
```

## Run it with Docker Compose

```bash
docker compose up --build -d
docker compose ps
```

- WordPress: http://localhost:8080
- phpMyAdmin: http://localhost:8081 (user `wpuser`, password `wppass123`)

Stop it with:

```bash
docker compose down
```

## Push the images to Docker Hub

Kubernetes downloads images from Docker Hub, so the images must be pushed first.

```bash
docker login
docker push chidi07/mywordpress:1.0
docker push chidi07/mydb:1.0
```

If you fork this project, replace `chidi07` with your own Docker Hub username in `docker-compose.yml` and `k8s.yaml`.

## Run it on Kubernetes (minikube)

```bash
minikube start
kubectl apply -f k8s.yaml
kubectl get pods
```

You should see 3 `wordpress` pods, 1 `db` pod and 1 `phpmyadmin` pod. To open the sites, use two terminals:

```bash
kubectl port-forward svc/wordpress 8080:80
kubectl port-forward svc/phpmyadmin 8081:80
```

Remove everything with:

```bash
kubectl delete -f k8s.yaml
minikube stop
```

## Notes and limits

- The passwords are demo values for practice. Do not reuse them. Real projects keep passwords in Kubernetes Secrets.
- There is no disk for the database, so its data is lost when the container or pod is replaced. A volume (Compose) or a PersistentVolumeClaim (Kubernetes) fixes this.
- The 3 WordPress pods do not share login keys or uploaded files, so a user may be logged out at random. A shared Secret and shared storage fix this.

## What I learned

Dockerfile builds. Compose connects. Docker Hub stores. Kubernetes keeps it alive.

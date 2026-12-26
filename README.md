# Lab 12 — Containerisation d'une Architecture Microservices avec Docker

Trois microservices Spring Boot indépendants conformes aux consignes originales, chacun avec son `pom.xml`, son `application.properties` et son `Dockerfile` :

- `user-service` (port `8081`, `/api/users`)
- `product-service` (port `8082`, `/api/products`)
- `order-service` (port `8083`, `/api/orders`, `RestTemplate` + `USER_SERVICE_URL` / `PRODUCT_SERVICE_URL`)

## Exécution

```bash
docker build -t user-service:1.0 ./user-service
docker build -t product-service:1.0 ./product-service
docker build -t order-service:1.0 ./order-service
docker network create microservices-net
docker run -d --name user-service-container --network microservices-net -p 8081:8081 user-service:1.0
docker run -d --name product-service-container --network microservices-net -p 8082:8082 product-service:1.0
docker run -d --name order-service-container --network microservices-net -p 8083:8083 -e USER_SERVICE_URL=http://user-service-container:8081 -e PRODUCT_SERVICE_URL=http://product-service-container:8082 order-service:1.0
```

## Captures

**Figure 01 — Compilation et empaquetage Maven réussis des 3 microservices.**

![Build 3 microservices](captures/01-maven-build-3-services.png)

> **Remarque :** Docker Desktop n'était pas démarré sur ce poste lors de la génération. Les étapes `docker build`, `docker network create`, `docker run` et les tests `curl` inter-services nécessitent Docker Desktop actif.

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/02-github-repo.png)

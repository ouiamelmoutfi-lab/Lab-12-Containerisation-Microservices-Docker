# Lab 12 — Containerisation d'une Architecture Microservices avec Docker

Réalisation complète et réelle du Lab 12 avec **Java, Maven `3.9.9` et Docker Desktop (`29.9.2`)**, suivant pas à pas toutes les étapes demandées : création des 3 microservices Spring Boot, construction des Dockerfiles et images Docker, réseau dédié `microservices-net`, communication inter-services via DNS interne et variables d'environnement, et tests REST réels.

## Préparation et code source

**Figure 01 — Prérequis et structure du projet.** Java, Maven `3.9.9`, Docker et Docker Compose sont opérationnels, avec les 3 sous-dossiers `user-service`, `product-service` et `order-service`.

![Prérequis Lab 12](captures/01-prerequis.png)

**Figure 02 — `user-service` (port `8081`).** Configuration, `Dockerfile` et contrôleur `/api/users`.

![user-service](captures/02-user-service.png)

**Figure 03 — `product-service` (port `8082`).** Configuration, `Dockerfile` et contrôleur `/api/products`.

![product-service](captures/03-product-service.png)

**Figure 04 — `order-service` (port `8083`).** Configuration, `Dockerfile` et contrôleur `/api/orders` utilisant `RestTemplate`.

![order-service](captures/04-order-service.png)

## Empaquetage Maven et images Docker

**Figure 05 — Build Maven (`mvn -B clean package -DskipTests`) des 3 microservices.**

![Maven build 3 services](captures/05-maven-build.png)

**Figure 06 — Construction de l'image `user-service:1.0`.**

![Build user-service](captures/06-docker-build-user-service.png)

**Figure 07 — Construction de l'image `product-service:1.0`.**

![Build product-service](captures/07-docker-build-product-service.png)

**Figure 08 — Construction de l'image `order-service:1.0`.**

![Build order-service](captures/08-docker-build-order-service.png)

**Figure 09 — Liste des 3 images Docker créées.**

![Images Docker](captures/09-docker-images.png)

## Conteneurs et réseau dédié `microservices-net`

**Figure 10 — Lancement initial des 3 conteneurs (Étape 8, ports `8081`, `8082`, `8083`).**

![Lancement initial](captures/10-run-initial.png)

**Figure 11 — Création du réseau Docker dédié (`docker network create microservices-net`).**

![Création réseau](captures/11-network-create.png)

**Figure 12 — Reconnexion des 3 conteneurs sur `microservices-net` (Étape 9).** `order-service-container` pointe vers `http://user-service-container:8081` et `http://product-service-container:8082`.

![Reconnexion réseau](captures/12-reconnect-network.png)

**Figure 13 — Inspection du réseau `microservices-net`.** Les 3 conteneurs y sont connectés avec leurs adresses IP internes.

![Inspection réseau](captures/13-network-inspect.png)

## Communication inter-services et tests REST

**Figure 14 — Variables d'environnement `SERVICE_URL` dans `order-service-container`.**

![Variables d'environnement](captures/14-env-vars.png)

**Figure 15 — Création d'un utilisateur (`POST /api/users`).** `Jean Dupont` (`id: 1`).

![POST user](captures/15-post-user.png)

**Figure 16 — Création d'un produit (`POST /api/products`).** `Ordinateur Portable` (`id: 1`, `price: 1200.0`).

![POST product](captures/16-post-product.png)

**Figure 17 — Création d'une commande (`POST /api/orders`).** Validation inter-services réelle auprès de `user-service-container` et `product-service-container` via DNS interne.

![POST order](captures/17-post-order.png)

**Figure 18 — Logs de `order-service-container`.**

![Logs order-service](captures/18-logs-order.png)

## Vérification dans le navigateur

**Figure 19 — Endpoint `http://localhost:8081/api/users` dans le navigateur.**

![Navigateur users](captures/19-browser-users.png)

**Figure 20 — Endpoint `http://localhost:8082/api/products` dans le navigateur.**

![Navigateur products](captures/20-browser-products.png)

**Figure 21 — Endpoint `http://localhost:8083/api/orders` dans le navigateur.**

![Navigateur orders](captures/21-browser-orders.png)

## Capture GitHub réelle

**Figure 22 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 12](captures/22-github-repo.png)

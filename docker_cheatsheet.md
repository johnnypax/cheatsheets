# Docker Cheatsheet

------------------------------------------------------------------------

## Verifica installazione e contesto

``` bash
docker version
# Mostra versione client/server Docker installata

docker info
# Mostra informazioni dettagliate sul daemon Docker

docker context ls
# Elenca i contesti Docker disponibili

docker context use default
# Imposta il contesto Docker attivo

docker system df
# Mostra spazio occupato da immagini, container e volumi
```

## Container -- Lifecycle

``` bash
docker ps
# Mostra i container attualmente in esecuzione

docker ps -a
# Mostra tutti i container (anche fermati)

docker run -it --rm ubuntu:24.04 bash
# Avvia un container interattivo e lo elimina alla chiusura

docker run -d --name web nginx:alpine
# Avvia nginx in background

docker start web
# Avvia un container fermato

docker stop web
# Ferma un container

docker restart web
# Riavvia il container

docker rm -f web
# Forza rimozione del container
```

## Logs ed esecuzione interna

``` bash
docker logs web
# Mostra i log del container

docker logs -f --tail 200 web
# Segue i log in tempo reale

docker exec -it web sh
# Entra nel container in modalità interattiva
```

## Run avanzato

``` bash
docker run -d --name api   -p 8080:8080   -e SPRING_PROFILES_ACTIVE=prod   --memory=512m --cpus=1.0   my-api:latest
# Avvia un container con porte, env e limiti risorse
```

## Debug e ispezione

``` bash
docker inspect web
# Mostra configurazione completa del container

docker inspect -f '{{.State.Status}}' web
# Mostra solo lo stato corrente

docker top web
# Mostra processi attivi nel container

docker stats
# Mostra utilizzo CPU/memoria in tempo reale

docker events
# Mostra eventi live del daemon
```

## Immagini

``` bash
docker pull nginx:alpine
# Scarica un'immagine

docker images
# Elenca immagini locali

docker rmi nginx:alpine
# Rimuove un'immagine

docker build -t myapp:1.0 .
# Costruisce un'immagine

docker tag myapp:1.0 myrepo/myapp:latest
# Assegna un nuovo tag

docker push myrepo/myapp:1.0
# Pubblica l'immagine

docker history myapp:1.0
# Mostra i layer dell'immagine
```

## Pulizia immagini

``` bash
docker image prune
# Rimuove immagini inutilizzate

docker builder prune
# Rimuove cache di build
```

## Volumi

``` bash
docker volume ls
# Elenca volumi

docker volume create mydata
# Crea volume

docker run -d --name db -v mydata:/var/lib/mysql mysql:8
# Avvia MySQL con volume persistente

docker volume inspect mydata
# Mostra dettagli volume

docker volume rm mydata
# Rimuove volume
```

## Networking

``` bash
docker network ls
# Elenca reti

docker network create mynet
# Crea rete bridge

docker run -d --name redis --network mynet redis:7-alpine
# Avvia Redis nella rete mynet

docker run -it --rm --network mynet alpine sh
# Avvia container nella stessa rete
```

Port mapping:

``` bash
docker run -d -p 8080:80 nginx:alpine
# Mappa porta host 8080 → container 80
```

## Limiti risorse e restart

``` bash
docker run -d --name worker   --cpus="1.5" --memory="512m"   --restart=unless-stopped   myworker:latest
# Avvia container con limiti e restart automatico
```

Restart disponibili: - no - on-failure\[:max-retries\] - always -
unless-stopped

## Logs avanzati

``` bash
docker inspect -f '{{.HostConfig.LogConfig.Type}}' web
# Mostra log driver

docker run -d --name web   --log-opt max-size=10m --log-opt max-file=3   nginx:alpine
# Abilita rotazione log
```

## Pulizia sistema

``` bash
docker system prune
# Rimuove risorse inutilizzate

docker system prune -a
# Rimuove anche immagini non referenziate

docker volume prune
# Rimuove volumi inutilizzati
```

## Docker Compose

``` bash
docker compose version
# Mostra versione Compose

docker compose up -d
# Avvia servizi in background

docker compose down
# Ferma e rimuove container

docker compose ps
# Mostra stato servizi

docker compose logs -f
# Segue log di tutti i servizi

docker compose exec api sh
# Esegue comando in un servizio

docker compose restart api
# Riavvia servizio

docker compose pull
# Scarica immagini definite

docker compose build
# Costruisce immagini

docker compose up -d --build
# Ricostruisce e avvia
```

Reset completo:

``` bash
docker compose down -v --remove-orphans
# Ferma tutto e rimuove volumi

docker compose up -d --build
# Riparte da zero
```

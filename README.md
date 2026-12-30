# Dostava hrane - namestitev

Zagon celotne aplikacije iz objavljenih slik. Koda storitev je v repozitorijih
[katalog](https://github.com/PRPO-projekt-dostave-hrane/katalog),
[placila](https://github.com/PRPO-projekt-dostave-hrane/placila) in
[narocila](https://github.com/PRPO-projekt-dostave-hrane/narocila).

## Lokalno (Docker Compose)

### Zahteve

- Docker

### Zagon

```shell
docker compose up -d
docker compose ps
```

| Storitev | Naslov | Swagger UI |
|---|---|---|
| narocila | http://localhost:8080 | http://localhost:8080/q/swagger-ui |
| katalog | http://localhost:8081 | http://localhost:8081/q/swagger-ui |
| placila | http://localhost:8082 | http://localhost:8082/q/swagger-ui |

Vsaka storitev ima svojo bazo PostgreSQL. Ob zagonu se naložijo testni podatki
(restavracije r-1 do r-3, jedi j-1 do j-3 in testna naročila).

### Ustavitev

```shell
docker compose down      # ustavi, podatki ostanejo
docker compose down -v   # ustavi in izbriše podatke
```

## Azure Container Instances

Navodila so v [aci/](aci/).
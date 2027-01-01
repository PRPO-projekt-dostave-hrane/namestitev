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
| spletna-aplikacija | http://localhost:4200 | — |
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

Storitev **placila** teče v Azure Container Instances skupaj s PostgreSQL v isti skupini vsebnikov ([aci/placila.yaml](aci/placila.yaml)). Vsebnika si delita omrežje, zato plačila bazo najdejo na `localhost:5432`. Podatki niso trajni: ob ponovni namestitvi je baza prazna.

Študentska naročnina dovoli le nekatere regije; uporabljena je `germanywestcentral`.

### Namestitev

```powershell
az group create -n prpo-rg -l westeurope
$env:DB_GESLO = "<geslo>"
(Get-Content aci/placila.yaml) -replace '<DB_GESLO>', $env:DB_GESLO | Set-Content $env:TEMP\placila-aci.yaml
az container create -g prpo-rg --file $env:TEMP\placila-aci.yaml
```

Geslo se vstavi le v začasno kopijo, v repozitoriju ga ni.

### Preizkus

```powershell
az container logs -g prpo-rg -n placila --container-name placila
```

Ko dnevnik izpiše `Listening on`, je storitev na
`http://prpo-placila-matick1.germanywestcentral.azurecontainer.io:8080/q/swagger-ui`.

### Izklop in ponovni zagon

```powershell
az container stop -g prpo-rg -n placila    # ustavljena skupina ne porablja kredita
az container start -g prpo-rg -n placila   # npr. pred zagovorom
az group delete -n prpo-rg                 # ob koncu: izbriše vse
```

## Azure Kubernetes Service

Celotna aplikacija teče v gruči AKS ([k8s/](k8s/)). Vsaka storitev ima Deployment s sondami na `/q/health/...` in Service, po katerem jo druge najdejo (`http://katalog:8080`). Javni naslov ima le `spletna-aplikacija` (Service tipa `LoadBalancer`); nginx v njej pošilja `/v1/...` storitvam znotraj gruče.

PostgreSQL teče v gruči kot storitev `baza` z diskom (PVC) in tremi bazami: `katalog`, `placila`, `narocila` ([k8s/baza.yaml](k8s/baza.yaml)). Upravljana baza Azure bi bila za produkcijo boljša izbira, a je študentska naročnina v dovoljenih regijah ne ponuja v najmanjši velikosti; baza v gruči se ustavi skupaj z gručo, zato ne porablja dodatnega kredita.

Gruča je v skupini `prpo-rg`, v regiji `austriaeast`, z enim vozliščem `Standard_B2s_v2` (2 vCPU, 8 GiB). Študentska naročnina dovoli le nekatere regije in velikosti, kvoto pa ima le za nekatere družine velikosti; v `germanywestcentral` se dovoljene velikosti in velikosti s kvoto ne prekrivajo, v `austriaeast` pa je `Standard_B2s_v2` dovoljen in ima kvoto. Dovoljene velikosti izpiše napaka ukaza `az aks create`, kvote pa `az vm list-usage -l <regija>`.

### Priprava (enkrat)

```powershell
az provider register --namespace Microsoft.ContainerService
```

### Gruča in namestitev

```powershell
az aks create -g prpo-rg -n prpo-aks -l austriaeast `
  --node-count 1 --node-vm-size Standard_B2s_v2 --tier free --generate-ssh-keys
az aks get-credentials -g prpo-rg -n prpo-aks

$env:DB_GESLO = "<geslo>"
kubectl create secret generic prpo-secret --from-literal=DB_PASSWORD=$env:DB_GESLO
kubectl apply -f k8s/
kubectl get pods --watch
```

Storitve se lahko zaženejo pred bazo; takrat se nekajkrat znova zaženejo, dokler baza ni pripravljena. Ko so vsi podi `1/1 Running`, javni naslov izpiše:

```powershell
kubectl get service spletna-aplikacija
```

Aplikacija je na `http://<EXTERNAL-IP>`.

### Iskanje napak

```powershell
kubectl describe pod <pod>        # dogodki: slika, sonde, viri
kubectl logs <pod> --previous     # dnevnik zagona, ki je padel
```

### Izklop

Gruča porablja kredit, dokler teče:

```powershell
az aks stop -g prpo-rg -n prpo-aks    # po testu
az aks start -g prpo-rg -n prpo-aks   # npr. pred zagovorom
```

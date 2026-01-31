# Laboratório Open5GS + Docker Compose (5G Core)

Este laboratório implanta um 5G Core (Open5GS) como serviços containerizados usando Docker Compose, visando um cenário futuro de integração com OpenRAN (ex.: UERANSIM).

---

## Ambiente

- Host Linux: Ubuntu (WSL2 no Windows)
- Docker + Docker Compose
- Open5GS: v2.7.6
- MongoDB: 8.0

---

## Estrutura do projeto

open5gs-docker-lab/
├── compose-files/
│ └── basic/
│ └── docker-compose.yaml
├── .env
├── start.sh
├── stop.sh
└── README.md


---

## Pré-requisitos

Verifique:

```bash
docker version
docker compose version
Configuração
Edite o arquivo .env e defina o IP do host (WSL):

DOCKER_HOST_IP=<ip_do_wsl>
Para descobrir o IP:

hostname -I
Build da imagem base
O deployment depende da imagem base do Open5GS:

make base-open5gs
docker image ls | grep base-open5gs
Subir o 5G Core
./start.sh
Ou manualmente:

docker compose -f compose-files/basic/docker-compose.yaml --env-file=.env up -d --build
Validação (evidências)
Containers ativos
docker ps
docker compose -f compose-files/basic/docker-compose.yaml --env-file=.env ps
Logs de boot
docker logs --tail 80 nrf
docker logs --tail 80 amf
docker logs --tail 80 smf
docker logs --tail 80 upf
Portas expostas (interfaces para RAN/UE)
AMF (N2/NGAP): 38412/SCTP

UPF (N3/GTP-U): 2152/UDP

MongoDB: 27017/TCP

ss -tulpn | grep -E "27017|38412"
ss -ulpn | grep -E "2152"
Desligar o ambiente
./stop.sh
Ou:

docker compose -f compose-files/basic/docker-compose.yaml --env-file=.env down --remove-orphans
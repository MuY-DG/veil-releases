# Veil Server Releases

Public release distribution repository for Veil VPS Server (binaries, one-line installer, offline bundles, and Docker Compose templates).

## 1. One-Line Online Install (Recommended)

```bash
bash -c "$(curl -sSL https://raw.githubusercontent.com/MuY-DG/veil-releases/main/install-server.sh)"
```

## 2. Pure Offline Install (Air-Gapped VPS)

Download `veil-server-offline-v0.4.0-linux-<arch>.tar.gz` from [Releases](https://github.com/MuY-DG/veil-releases/releases), upload to your VPS, and run:

```bash
tar -xzf veil-server-offline-v0.4.0-linux-amd64.tar.gz
cd veil-server-offline-v0.4.0-linux-amd64
sudo bash install-server.sh --offline --mode nodomain --address <VPS_IP> --name "Offline-1"
```

## 3. Docker Compose Install

```bash
curl -fsSLO https://raw.githubusercontent.com/MuY-DG/veil-releases/main/docker-compose.yml
printf 'VEIL_DOMAIN=us1.example.com\nVEIL_NODE_NAME=US-Docker-1\n' > .env
docker compose up -d
docker compose logs veil-server
```

Image: `ghcr.io/muy-dg/veil-server:latest` (`linux/amd64`, `linux/arm64`)

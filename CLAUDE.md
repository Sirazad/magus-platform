# magus-platform

## Purpose
This repo is infrastructure only. It contains no application code.
It orchestrates all services running on sirazad.com via docker-compose
and manages the nginx reverse proxy that routes traffic by subdomain.

## Server
- Provider: Hetzner CAX11, ARM64, Ubuntu 24.04
- IP: 46.224.113.65
- User: deploy
- All repos live as siblings under /home/deploy/

## Directory layout on server
/home/deploy/
├── platform/    ← this repo
├── inventory/   ← Sirazad/inventory
└── landing/     ← Sirazad/magus-landing

## Sibling repo paths
- Inventory backend:  ../inventory/backend
- Inventory frontend: ../inventory/frontend
- Landing:            ../landing

## Domain routing
- sirazad.com / www.sirazad.com  → landing container
- inventory.sirazad.com          → inventory frontend container

## Networking
- Only nginx-proxy binds a host port (80)
- All other containers are internal-only (no ports: mapping)
- All services on shared Docker network: platform-net

## Volumes
- inventory_postgres-data: external, must never be renamed or deleted
- Each service owns its own named volume, no sharing between services

## Hard rules — never violate these
- Never run docker compose down
- Never use the -v flag with any docker command
- Never rename or modify existing postgres volumes
- Never add SSL config — Cloudflare handles HTTPS (Flexible mode)
- All Docker images must be ARM64-compatible (use alpine variants)
- Never expose backend or database ports publicly

## Deploy commands
Full deploy:
  cd /home/deploy/platform && git pull
  cd ../inventory && git pull && cd ../platform
  cd ../landing && git pull && cd ../platform
  docker compose up -d --build

Single service (example):
  cd /home/deploy/inventory && git pull
  cd ../platform
  docker compose up -d --build inventory-backend inventory-frontend

## docker-compose.yml location
At the root of this repo. References sibling repos via ../ relative paths.

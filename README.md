# Inventory & Trade Service

![Static Badge](https://img.shields.io/badge/Made%20with-Go-%23007D9C?style=flat-square&labelColor=%2300acd6)


![GitHub go.mod Go version](https://img.shields.io/github/go-mod/go-version/m1llky/inventory-trade-service)

A marketplace backend where users manage characters with inventories and trade items with each other. Built to cover a production-like Go stack within a single cohesive project.

## Features

### Phase 1 — Go + PostgreSQL
- [x] Project setup
- [ ] Auth (register, login, JWT)
- [ ] Character management
- [ ] Item catalog
- [ ] Inventory
- [ ] Marketplace (list, delist, buy)
- [ ] Trade history

### Phase 2 — Redis
- [ ] Rate limiting on marketplace endpoints
- [ ] Active listings cache with invalidation

### Phase 3 — Kafka + Notification Service
- [ ] Trade event publishing
- [ ] Notification Service (consumer + notifications API)

### Phase 4 — TUI client
- [ ] Auth screens
- [ ] Main menu
- [ ] Inventory screen
- [ ] Marketplace screen
- [ ] Trade history screen

## Stack

| Component | Technology |
|-----------|------------|
| Language | Go |
| Router | chi |
| Database | PostgreSQL + pgx |
| Cache | Redis |
| Message broker | Kafka |
| Auth | JWT |
| Containerization | Docker + docker-compose |
| CI/CD | GitHub Actions |
| TUI client | Bubble Tea + Huh + Lip Gloss |

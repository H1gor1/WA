# WorkAdventure — Infraestrutura

Versionamento da infraestrutura que roda o **WorkAdventure** no servidor
(`pdc.higorlino.dev`), **sem os segredos**.

Este repo contém **somente a configuração** de infraestrutura (proxy, vídeo, TURN).
O código/front do WorkAdventure em si fica em `/home/ubuntu/workadventure`, que é
um **repo git separado** (fork oficial `github.com/workadventure/workadventure`).

## Estrutura

```
workadventure-infra/
├── README.md
├── caddy/          # Proxy reverso + TLS (Let's Encrypt) — rotas pdc/livekit
├── livekit/        # SFU de vídeo (chamadas) — host networking
└── coturn/         # TURN server — host networking
```

> O deploy do WorkAdventure (`docker-compose.yaml`, `.env`, mapas, wokas, etc.)
> vive no repo `workadventure/` — veja `git -C /home/ubuntu/workadventure`.

## O que está rodando

| Serviço | Pasta | Rede | Portas |
|---|---|---|---|
| Caddy (proxy) | `caddy/` | bridge + redes externas | 80, 443 |
| LiveKit (vídeo) | `livekit/` | host | 7880, 7881, UDP 50000-50300 |
| LiveKit Redis | `livekit/` | host | 6379 (loopback) |
| Coturn (TURN) | `coturn/` | host | 3478, UDP 10000-10050 |

## Segredos

Os arquivos com credenciais **reais** foram **removidos/sanitizados** deste repo:

- `livekit/.env` → não versionado (use `livekit/.env.example`)
- `coturn/.env` → não versionado (use `coturn/.env.example`)
- `livekit/livekit-config.yaml` → chave substituída por `CHANGE_ME_...`
- `coturn/turnserver.conf` → `static-auth-secret` substituído por `CHANGE_ME_...`

**Regra:** nunca commitar `.env` ou valores reais de chave/secret.

## Dependências externas

- O Caddy se conecta a redes docker **externas** (`cantinhov2_chat-net`,
  `whatsappstickerbot_default`, `workadventure_default`) — ver `caddy/docker-compose.yml`.
- O LiveKit (TURN TLS 5349) usa o certificado emitido pelo Caddy, via volume
  `cantinhov2_caddydata`.
- Os domínios `pdc`, `livekit.pdc` e `turn.pdc` (Cloudflare, DNS-only) apontam para
  o IP público do servidor.

## Deploy

Cada pasta tem seu próprio `docker compose up -d` (o WorkAdventure roda via
`docker compose` em `/home/ubuntu/workadventure`). Ordem recomendada na 1ª vez:
1. `caddy` (gera certificados)
2. `livekit` (usa o cert do caddy no TURN)
3. `coturn`
4. WorkAdventure (em `/home/ubuntu/workadventure`)

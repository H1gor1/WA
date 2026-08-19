# LiveKit (para WorkAdventure - pdc.higorlino.dev)

Servidor de áudio/vídeo WebRTC para o WorkAdventure, com **host networking**
(evita o docker-proxy, que derrubava o servidor) e **limites de memória**
(servidor tem só 3.6GB, uso de ~15 pessoas).

## Subir

```bash
cd /home/ubuntu/livekit
docker compose up -d
```

## O que está configurado

| Item | Valor |
|------|-------|
| Signal (HTTP/WS) | `:7880` (proxied via caddy em `livekit.pdc.higorlino.dev`) |
| WebRTC TCP | `:7881` |
| WebRTC UDP | `50000-50300` (300 portas) |
| TURN embutido | `:5349` tcp/udp (desabilitado até ter certificado) |
| Redis | `livekit-redis` host net, bind 127.0.0.1:6379, maxmemory 64mb |
| Limite RAM livekit | 512MB |
| Limite RAM redis | 128MB |

> ⚠️ `network_mode: host` — o LiveKit escuta direto nas portas do host.
> **Não volte para bridge com portas publicadas**: cada porta publicada cria
> processos `docker-proxy` (~5MB cada) e com range grande derruba o servidor.

## Chaves (API)

Em `.env`:
```
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=CHANGE_ME_LIVEKIT_SECRET
```

Essas mesmas chaves precisam ir para o `.env` do WorkAdventure:
```
LIVEKIT_HOST=https://livekit.pdc.higorlino.dev
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=CHANGE_ME_LIVEKIT_SECRET
```

## Habilitar TURN (após DNS + certificado)

Depois que o caddy emitir o certificado de `livekit.pdc.higorlino.dev`
(em `/data/caddy/certificates/.../livekit.pdc.higorlino.dev/`), descomente o
bloco `turn:` no `livekit-config.yaml` e reinicie:

```bash
docker compose restart livekit
```

## Portas a liberar no provedor (Tencent Cloud)

- TCP/UDP `5349` (TURN, quando habilitado)
- TCP `7881` (WebRTC TCP)
- UDP `50000-50300` (WebRTC media)
# Coturn (TURN do WorkAdventure)

TURN server para chamadas de 1-a-1 e grupos pequenos do WorkAdventure
(o LiveKit cobre as bolhas com mais de 4 usuários).

Usa **host networking** (sem docker-proxy) e **credenciais temporárias**
(`use-auth-secret` + `static-auth-secret`), que é exatamente o que o
WorkAdventure gera (HMAC-SHA1 com username `timestamp:userId`).

## Subir

```bash
cd /home/ubuntu/coturn
docker compose up -d
```

## O que está configurado

| Item | Valor |
|------|-------|
| TURN (UDP+TCP) | `:3478` |
| Relay UDP | `10000-10020` (21 portas) |
| Credenciais | `static-auth-secret` (expiráveis) |
| Rede | host (não usa docker-proxy) |
| Limite RAM | 128MB |

## Segredo

Em `.env`:
```
TURN_STATIC_AUTH_SECRET=CHANGE_ME_TURN_STATIC_AUTH_SECRET
```

Mesmo segredo precisa ir no `.env` do WorkAdventure:
```
TURN_SERVER=turn:turn.pdc.higorlino.dev:3478
TURN_STATIC_AUTH_SECRET=CHANGE_ME_TURN_STATIC_AUTH_SECRET
TURN_CREDENTIALS_RENEWAL_TIME=10800000
```

## Portas a liberar no provedor (Tencent Cloud)

- UDP/TCP `3478` (TURN)
- UDP `10000-10020` (relay)

## Testar

Com o navegador, use https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/
e adicione:
- TURN URI: `turn:turn.pdc.higorlino.dev:3478`
- username/password: gere com o script do WorkAdventure (username
  `<timestamp>:<nome>` e password = HMAC-SHA1 base64 do username com o secret),
  ou use `turnutils_uclient` se disponível.

> TLS no coturn (`turn:...:5349` / 443) fica para depois — as portas 443 e
> 5349 já estão ocupadas (caddy e TURN do LiveKit).
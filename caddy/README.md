# Caddy central

Proxy reverso único para todos os projetos (substitui o `chat-caddy` do Cantinhov2).

## Como funciona

O caddy entra nas redes Docker de cada projeto e encaminha os domínios
para os containers pelo nome (DNS do Docker).

## Editar rotas

1. Edite `Caddyfile` e adicione o domínio que quiser:

   ```
   meuapp.higorlino.dev {
       reverse_proxy nome-do-container:porta
   }
   ```

2. O container alvo precisa estar na mesma rede do caddy.
   No `docker-compose.yml` do projeto, adicione:

   ```yaml
   services:
     app:
       networks:
         - default
         - caddy-proxy  # ou a rede externa do projeto existente

   networks:
     caddy-proxy:
       external: true
       name: whatsappstickerbot_default  # exemplo
   ```

   E inclua essa rede em `networks` neste `docker-compose.yml`.

3. Recarregue o caddy:

   ```bash
   cd /home/ubuntu/caddy && docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

## Redes em uso

| Rede                    | Projeto            | Serviços acessíveis        |
|-------------------------|--------------------|----------------------------|
| cantinhov2_chat-net     | Cantinhov2         | api:8080, minio:9000       |
| whatsappstickerbot_default | WhatsappStickerBot | whatsappstickerbot-app-1:3000 |
| workadventure_default   | WorkAdventure      | play:3000/3001, back:8080, uploader:8080, icon:8080, map-storage:3000 |

## Rotas atuais

- `api.higorlino.dev` → Cantinhov2 API
- `cdn.higorlino.dev` → Minio
- `wppbot.higorlino.dev` → WhatsappStickerBot
- `livekit.pdc.higorlino.dev` → LiveKit (host network, porta 7880)
- `pdc.higorlino.dev` → WorkAdventure (play, /ws, /api, /uploader, /icon, /map-storage)

## Comandos úteis

```bash
docker compose up -d      # subir
docker compose down       # parar (mantém dados de certificado)
docker compose logs -f    # logs
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
```

Os certificados TLS ficam nos volumes `cantinhov2_caddydata` /
`cantinhov2_caddyconfig` (herdados do antigo `chat-caddy` para não reemitir).
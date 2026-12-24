# tiktok-shop-sync

Integración **directa** de Moreka con **TikTok Shop** (sin intermediarios),
desplegada en el droplet de DigitalOcean (`/opt/tiktok-shop-sync`, proceso PM2
`tiktok-shop-sync`, escucha interna `127.0.0.1:3130`).

Decisión de Eduardo (24 dic 2026): conexión directa por API oficial, no el
puente de T1 Comercios. **Bsale manda**: Bsale es el maestro de catálogo,
precios y stock.

## Estado: ETAPA 1 — esqueleto

- `GET /health` responde el estado y si ya hay credenciales cargadas.
- `GET /oauth/callback` y `POST /webhooks` existen como *stubs* (responden 501)
  para fijar desde ya las rutas que usará el flujo real.
- **Sin credenciales todavía**: falta el registro de desarrollador y la
  autorización de la tienda (pasos con Eduardo, ver abajo).

## Ruta exacta de registro y autorización (documentación oficial de TikTok Shop)

Portal: **TikTok Shop Partner Center** — `https://partner.tiktokshop.com`
(para tiendas fuera de EE. UU.; EE. UU. usa `partner.us.tiktokshop.com`).

1. **Registro como «TikTok Shop seller developer»** *(requiere a Eduardo)*:
   iniciar sesión en Partner Center con la **cuenta dueña de la tienda** de
   TikTok Shop y completar el onboarding de desarrollador. Un vendedor que
   integra su propia tienda se registra como *seller developer* (no como
   agencia/ISV, que sí pasa revisión de empresa).
2. **Crear la app**: Partner Center → **App & Service** → **Create app &
   service** → tipo **Custom** (se distribuye en privado por enlace de
   autorización; no pasa por la revisión del App Store, salvo que la categoría
   «Connector» la dispare — posible, asumir que puede pedir revisión).
   - **Service category**: Connector.
   - **Market** y **Seller type** (Local): se fijan al crear y **pueden no ser
     editables después** — elegir México/Local con cuidado.
   - **Enable API**: activado.
   - **Redirect URL**: la URL pública que se defina para este servicio
     (`/oauth/callback`); se fija al construir la etapa 2 (hoy el servicio solo
     escucha en 127.0.0.1; falta exponer la ruta por nginx/subdominio).
3. **Activar TODOS los scopes desde el inicio** (App → **Manage API**): un
   scope agregado después obliga a que la tienda **re-autorice** la app.
   Scopes a activar (claves oficiales):
   - `seller.authorization.info` — tiendas autorizadas y webhooks (obligatorio).
   - `seller.shop.info` — información de la tienda.
   - `seller.order.info` — buscar y leer pedidos.
   - `seller.product.basic` — productos, SKUs, inventario, categorías.
   - `seller.product.write` — crear/editar productos, precios e inventario.
   - `seller.product.delete` — borrar/recuperar productos (por completitud).
   - Fulfillment (paquetes, envíos, tracking), Logistics, Return & Refund
     (`seller.return_refund.basic` según catálogo del panel) y
     `seller.finance.info` — finanzas y liquidaciones.
   - *Affiliate* solo si algún día se usa; requiere aprobación aparte de TikTok.
4. **Publicar la app** desde su página de detalle (app Custom: publicación
   inmediata en el caso normal).
5. **Copiar las credenciales**: App & Service → la app → **App credentials /
   Basic information**: `App Key`, `App Secret` y `Service ID` (el ID junto al
   nombre de la app; es el que lleva el enlace de autorización). Esos tres
   valores van al `.env` del servidor (captura segura, nunca al repo).
6. **Autorización de la tienda** *(requiere a Eduardo)*: abrir el enlace de
   autorización del mercado (`https://services.tiktokshop.com/open/authorize`
   con el Service ID), iniciar sesión con la cuenta principal de la tienda y
   aprobar los permisos. El `code` resultante (válido ~30 min) llega al
   Redirect URL; el servicio lo intercambia por `access_token` (~7 días) y
   `refresh_token`, que se guardan en el `.env`. El servicio refrescará el
   access token solo.
7. **Webhooks**: en la app, suscribir los eventos de pedidos y configurar la
   Webhook URL cuando la ruta pública exista (etapa 2).

API base: `https://open-api.tiktokglobalshop.com`. Llamadas firmadas
HMAC-SHA256 con App Key + App Secret + access token + `shop_cipher`.

## Flujo común (diseño — etapa 2, espejo del programa de Walmart)

**Pedidos TikTok Shop → Bsale**
1. Polling/webhook de pedidos nuevos en TikTok Shop (estados por pagar/enviados
   según la regla que se defina, igual que Walmart: solo pedidos confirmados).
2. Por cada pedido: crear **un documento en Bsale** con el detalle por SKU
   (SKU del marketplace = SKU de Bsale; si un SKU no existe en Bsale, se
   registra la excepción y NO se crea el documento a medias).
3. Idempotencia: marca de agua + registro de pedidos ya creados (nunca duplicar).
4. **Oficina destino: DECISIÓN PENDIENTE de Eduardo.** Los demás marketplaces
   (Walmart, Amazon) crean sus documentos en la **oficina 2 (Madero)**; la fase
   1 de T1 también se definió desde Madero. Se propone oficina 2, a confirmar.

**Bsale → TikTok Shop (precios y stock)**
1. Bsale manda: precios de la lista que se defina y stock de la oficina
   asignada, por SKU.
2. Actualización por la API de productos (`seller.product.write`) en lotes,
   con registro de cambios y errores (reportar solo cambios/errores).

## Credenciales (solo en `/opt/tiktok-shop-sync/.env`, permisos 600)

| Variable | Qué es | Estado |
|---|---|---|
| `TIKTOK_APP_KEY` | App Key de la app Custom | ⏳ falta (paso 5) |
| `TIKTOK_APP_SECRET` | App Secret de la app | ⏳ falta (paso 5) |
| `TIKTOK_SERVICE_ID` | Service ID de la app | ⏳ falta (paso 5) |
| `TIKTOK_ACCESS_TOKEN` | Token del vendedor (OAuth) | ⏳ falta (paso 6) |
| `TIKTOK_REFRESH_TOKEN` | Refresh token del vendedor | ⏳ falta (paso 6) |
| `TIKTOK_SHOP_CIPHER` | Cipher de la tienda autorizada | ⏳ falta (paso 6) |
| `BSALE_API_TOKEN` | Token API de Bsale | ⏳ etapa 2 |
| `BSALE_OFFICE_ID` | Oficina destino en Bsale | ⏳ decisión de Eduardo |

## Operación

```bash
sudo pm2 status tiktok-shop-sync
sudo pm2 logs tiktok-shop-sync
curl http://127.0.0.1:3130/health
```

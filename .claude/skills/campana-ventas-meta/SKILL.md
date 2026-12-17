---
name: campana-ventas-meta
description: Arma en borrador una campaña de VENTAS WEB en Meta (Shopify + píxel) para un producto de Electrosorios, reutilizando los mejores videos y copys de su campaña de mensajes actual. Úsalo cuando Emerson diga "campaña de ventas", "pasá este producto a ventas", "hacé la campaña web de X" o pida repetir lo del reflector solar.
---

# Campaña de ventas web en Meta (proceso probado con el Reflector Solar, 16 dic 2026)

Cuenta de anuncios `849134127466175` · Página Electrosorios `998335786705704` · Instagram @electrosorios_503 `17841417367393717` · Píxel "Electrosorios" `27145753931711277` · Tienda electrosorios.shop.
Nada se publica sin el "sí" de Emerson: todo queda en BORRADOR.

## 1. Elegir los mejores videos
- `ads_get_ad_entities` nivel `ad`, filtro `campaign.id` = campaña de mensajes del producto, últimos 14 días: gasto, chats (`onsite_conversion.messaging_conversation_started_7d`), costo por chat, CTR, thruplays.
- Quedarse con los 2–3 que más chats traen a menor costo (ignorar los que casi no gastaron).
- `ads_get_creatives` con esos creative_id → copiar `body` (los copys).

## 2. Conseguir los archivos de video
- Los anuncios hechos desde publicaciones de la página NO dejan bajar el video. Emerson los sube a Drive: **Videos para anuncios** (`1D-E2nVY_ROG1fSbx0TIq-2TN219Fpan3`) → subcarpeta del producto (crearla con `create_file` tipo carpeta si no existe y pasarle el enlace).
- Listar con `search_files` (`parentId = '<carpeta>'`) y bajar cada uno con `download_file_content` (se guarda solo como archivo).
- Sacar un fotograma (`ffmpeg -ss 1`) para ver qué video es cuál y qué precio muestra en pantalla.

## 3. Subirlos a Meta
- `ads_create_upload_url` puede no estar habilitado. Camino que funciona:
  1. `vidiq_video_upload` con `localFile` (gratis) → da una URL de subida.
  2. Subir con curl (POST `x-goog-resumable: start` → PUT del archivo a la `location`).
  3. `vidiq_video_upload` con `uploadId` → `videoUrl` público.
  4. `ads_creative_upload_media` con `upload_source=URL`, `media_type=VIDEO`.
  5. `ads_get_ad_videos` hasta `video_status = ready`.

## 4. Precio y tienda
- Revisar cuadro por cuadro cada video (ffmpeg, 6 frames): que el precio pegado en el video sea el mismo del bot de Oriana, la web y el copy, y que NO aparezcan logos, direcciones o precios de otras tiendas (ya pasó: videos con "Tecnoval Guayaquil" e "IMProtextil $10"). Esos no se usan.
- Si el precio del video quedó viejo: tapar la franja con ffmpeg (drawbox amarillo + drawtext negro con el precio nuevo), gratis, y volver a subir.
- El precio de la web tiene que ser el MISMO que dicen el video y el copy. Cambiarlo con `productVariantsBulkUpdate` (cargar antes la skill admin-graphql de Shopify).
- Si el copy promete "2 por $X", hace falta un descuento automático en Shopify (preguntar a Emerson fecha de inicio/fin antes de crearlo).
- Pago contra entrega debe estar activo, si no, nadie puede comprar.
- Revisar en el píxel (`ads_get_dataset_stats`) si llegan eventos `Purchase`.

## 5. Estructura que más vende (lo que se deja y lo que no)
- Campaña `OUTCOME_SALES`, presupuesto de CAMPAÑA (CBO) diario, puja "mayor volumen" (sin tope). Prueba: $10/día x 7 días.
- 1 solo conjunto: El Salvador, 18+, **Público Advantage+** (sin intereses), **ubicaciones Advantage+**, destino WEBSITE, optimizar `OFFSITE_CONVERSIONS` con píxel + `PURCHASE`. Atribución 7 días clic + 1 día vista.
- 1 anuncio por video (no conjuntos separados). Cada creativo con `ads_create_creative`: video, `primary_texts` = los 2 copys ganadores (el del video primero), `headlines` = ["Producto · $precio", "Envío GRATIS · Pagás al recibir"], botón `SHOP_NOW`, link = página del producto en Shopify, `url_tags` con utm_campaign y utm_content por video.
- En el copy cambiar solo el cierre: "Escribinos por WhatsApp" → "Pedilo aquí y pagás al recibir".
- NO: segmentar por intereses, edades cerradas, varios conjuntos con poco presupuesto, apagar la campaña de mensajes que ya vende (las dos conviven).

## 6. Verificar y entregar
- `ads_get_ad_entities object_state=draft object_ids=[campaña]` → revisar `active_errors`.
- Mostrar a Emerson: estructura, presupuesto, copys, link. Publicar solo con su "sí" (`ads_activate_entity` sobre la campaña).
- Reglas después de publicar: 72 h sin tocar; si el costo por compra queda bajo el máximo del producto 3 días seguidos → subir 20–30%.

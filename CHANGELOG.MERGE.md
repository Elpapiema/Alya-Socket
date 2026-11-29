# Changelog de integración — Alya Socket

Fecha de integración: 2026-11-28

## Base

- Base oficial: `baileys` `7.0.0-rc14`.
- Referencia MOD revisada: `@itsliaaa/baileys` `0.5.6`.
- Se conserva la implementación oficial de socket, Signal, WAProto y envío/recepción de mensajes. La MOD y la RC oficial no comparten el mismo árbol de fuentes, por lo que reemplazarlos completos habría introducido regresiones.

## Incorporado desde la MOD

- `KeyedDB`: colección indexada y ordenada para datos en memoria.
- `Store`: `makeInMemoryStore`, diccionario ordenado y repositorio de objetos; exportados desde la entrada principal.
- `getLinkPreview`: extracción de metadatos HTML sin dependencia adicional.
- `HttpError`: error HTTP compatible con consumidores que esperan la forma de Boom (`isBoom`, `output`, `statusCode`).
- Soporte para el contenedor protobuf `audioStickerMessage`: recepción, normalización y envío mediante `audioSticker: true` junto a un `sticker`.

Ejemplo de envío:

```js
await sock.sendMessage(jid, {
  sticker: { url: './sticker.webp' },
  audioSticker: true
})
```

## Novedades MOD revisadas, pendientes de portado específico

Estas mejoras afectan internals distintos entre ambas ramas y no se copiaron a ciegas:

- Subida de media para newsletters, mapas de ruta/HKDF y tipos `genai_sticker`.
- Reintentos cifrados, recuperación de `phash`, ACK de mensajes y manejo de notificaciones de dispositivos/MEX.
- Cambios de presencia, estado offline y cierre de WebSocket.
- Actualizaciones de WAProto y de la versión de socket de la MOD.
- Refactor de estados de autenticación y transporte Signal Rust/WASM.

## Compatibilidad

- API oficial de `7.0.0-rc14` se mantiene.
- Las nuevas utilidades se pueden importar desde `alya-socket` directamente.
- `Store` fue ajustado para obtener `proto` desde `WAProto`, compatible con la base oficial.

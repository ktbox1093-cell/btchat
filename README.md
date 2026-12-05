# BTChat Bridge: Nokia E72 <-> bitchat (Android)

App Android que hace de puente entre el chat BTChat del Nokia E72 (Bluetooth clásico) y el chat
público de la malla bitchat (Bluetooth LE).

```
 Nokia E72  --Bluetooth clásico (SPP)-->  [ BTChat Bridge ]  <--BLE (protocolo bitchat)--  bitchat Android/iOS
```

## Qué hace
- Se anuncia por BLE como un dispositivo bitchat (mismo servicio y característica) con su propia identidad
  firmada (Ed25519). Los teléfonos con bitchat se conectan a él como a cualquier otro nodo.
- Lo que escribe un E72 aparece en bitchat como `[apodo] texto`, enviado por el nodo "e72-bridge".
- Lo que se escribe en el chat público de bitchat llega al E72 con el apodo de quien lo escribió
  (con `?` si no se pudo verificar la firma).
- Si el canal de los E72 tiene clave, pon la misma clave en el puente.

## Límites (importante)
- Solo el chat público de bitchat (#bluetooth). No hay mensajes privados con bitchat (requeriría Noise).
- El puente no reenvía paquetes de otros nodos bitchat: es un extremo, no un relevo.
- Todos los E72 aparecen en bitchat con un solo nombre (el del puente); su apodo va dentro del texto.
- Los mensajes privados `/pm` del E72 solo circulan entre E72.

## Estado de pruebas (sé honesto contigo)
- Probado en PC: codificación/decodificación de paquetes, firma y verificación Ed25519, anuncios,
  traducción E72<->bitchat, cifrado, deduplicación (`test/BT.java`, ver el workflow).
- NO probado: la compilación del APK, el Bluetooth real en Android, ni la interoperabilidad con la app
  bitchat real. El formato sigue la documentación pública del protocolo (cabecera v1, tipo 0x01 anuncio,
  0x02 mensaje público, firma sobre el paquete con TTL=0 y relleno PKCS#7). Si bitchat no muestra los
  mensajes, el registro de la app dice qué llegó y qué se rechazó: pásamelo y lo ajusto.

## Compilar el APK (GitHub Actions)
1. Sube esta carpeta (con `.github/`) a un repositorio tuyo.
2. Actions -> "Build BTChat Bridge APK" -> Run workflow.
3. Descarga el artefacto `BtChatBridge-apk` (app-debug.apk) e instálalo (permite "orígenes desconocidos").

## Usar
1. Empareja el Nokia E72 con el teléfono Android (Ajustes -> Bluetooth), o usa "Visible 5 min".
2. Abre BTChat Bridge, pon apodo (y clave si usas cifrado), pulsa **Iniciar** y acepta los permisos.
3. En el E72 abre BTChat (v1.1) y pulsa Opciones -> Buscar: encontrará el teléfono y se conectará.
4. Abre bitchat en el teléfono (o en otro): verá al nodo del puente y los mensajes pasarán en ambos sentidos.

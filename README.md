# Mando Virtual — cliente Flutter (APK)

Cliente nativo Android del proyecto **Mando Virtual para Carreras**. Sustituye a la PWA del navegador y habla directamente con el servidor Python mediante WebSocket, usando el mismo protocolo binario `MVGP`.

Repositorio: <https://github.com/Giovanni-LF/mando-virtual-apk>

> **Estado:** app completa, con modo carreras apaisado, HUD y giroscopio por acelerómetro. El build en GitHub Actions está verde (`Build Flutter APK`). La compilación se hace en la nube porque descargar Flutter + Android SDK localmente es demasiado lento en esta conexión.

---

## Índice

- [Estructura](#estructura)
- [Compilar el APK](#compilar-el-apk)
- [Instalación en el móvil](#instalación-en-el-móvil)
- [Uso](#uso)
- [Modo carreras](#modo-carreras)
- [Giroscopio](#giroscopio)
- [Protocolo implementado](#protocolo-implementado)
- [Solución de problemas](#solución-de-problemas)

---

## Estructura

```
flutter_app_src/
├── lib/main.dart                       # Toda la app: UI, protocolo, giroscopio, HUD
├── pubspec.yaml                        # Dependencias fijadas
└── .github/workflows/build-apk.yml     # Genera el proyecto Android y compila remotamente
```

El workflow ejecuta `flutter create --platforms=android` y después parchea el manifiesto generado para añadir:

- permisos de red (`INTERNET`, `ACCESS_NETWORK_STATE`),
- `usesCleartextTraffic="true"` (necesario para `ws://`),
- el nombre **Mando Virtual**.

Por eso `android/` no se versiona en el repositorio.

Dependencias: `flutter/material`, `flutter/services`, `sensors_plus` y `web_socket_channel`. No se añadieron paquetes externos para el diseño: todo se dibuja con `CustomPaint`, gradientes y sombras.

---

## Compilar el APK

El repositorio local ya tiene el remote configurado y el historial al día. Para lanzar un build:

```bash
cd /home/Giovanni/MandoVirtualParaCarreras/flutter_app_src
git push
```

En GitHub → **Actions** → workflow **Build Flutter APK** (~5–10 min):

1. `actions/setup-java@v5` con Java 21.
2. `flutter-action` con Flutter stable 3.50.1.
3. `flutter create --platforms=android --project-name mando_virtual .`
4. Parcheo del manifiesto (Python).
5. `rm -rf test` (elimina el test autogenerado, que referencia `material_ui`/`MyApp` y rompe `flutter analyze`).
6. `flutter pub get`
7. `flutter analyze --no-fatal-warnings --no-fatal-infos`
8. `flutter build apk --release --split-per-abi`

Al terminar, descarga el artefacto **`mando-virtual-apks`**. Los APKs se generan separados por arquitectura.

### Compilar en local (si algún día la red es rápida)

Necesitas Flutter 3.50.1 y Android SDK (platform 35, build-tools 35.0.0):

```bash
flutter create --platforms=android --project-name mando_virtual .
flutter pub get
flutter analyze --no-fatal-warnings --no-fatal-infos
flutter build apk --release --split-per-abi
```

Los APKs quedan en `build/app/outputs/flutter-apk/`.

>Si editas `lib/main.dart`, comprueba siempre que compile antes de hacer `git push`: cada push dispara un build de ~10 min.

---

## Instalación en el móvil

1. Descarga el ZIP del artefacto y extráelo.
2. Instala `app-arm64-v8a-release.apk` (caso habitual en móviles modernos):

   ```bash
   adb install app-arm64-v8a-release.apk
   ```

3. O copia el APK al teléfono y ábrelo desde el gestor de archivos (hay que permitir "instalar apps desconocidas").

Si tu móvil es de 32 bits usa `app-armeabi-v7a-release.apk`; para x86_64, `app-x86_64-release.apk`.

---

## Uso

1. Arranca el servidor en la PC:

   ```bash
   cd /home/Giovanni/MandoVirtualParaCarreras
   python3 server/main.py
   ```

2. Abre la app. Por defecto intenta `ws://192.168.0.104:8765/ws`.
3. Cambia la IP si hace falta en el campo **URL WebSocket** (debe terminar en `/ws`).
4. Elige **Perfil** y **Plantilla** en los desplegables. El panel `/admin` de la PC refleja los paquetes/s.
5. Para desconectar, pulsa el botón de encendido (⏻) en la esquina superior.

El cambio de perfil también puede venir del PC: la app recibe `{"cmd":"set_profile","profile_id":N}` y actualiza el layout automáticamente.

---

## Modo carreras

Al conectar con el **perfil Volante** (`1`), la app entra en pantalla apaisada inmersiva (sin AppBar ni scroll), con:

| Zona | Controles |
|------|-----------|
| Izquierda | Volante arrastrable con el dedo, botones **GYRO** y **CENTRAR** |
| Centro | Marchas `+`/`−`, indicador de marcha y freno de mano |
| Derecha | Pedales **FRENO** y **GAS**, embrague y botones A/B/X/Y/BACK/START |
| Overlay | Estado `EN LÍNEA`, contador `PPS`, ⚙️ ajustes y ⏻ desconectar |

Estética neón + carbono: fondo con degradado radial, textura diagonal y rejilla; aro con glow, arco de giro con marcas y zonas rojas; pedales con relleno y reglón de escala.

### Presets de juego

En ⚙️ → **Preset de juego** hay cuatro ajustes listos para usar que aplican a la vez bloqueo del volante, pedales, skin y rango del giroscopio:

| Preset | Juegos | Bloqueo | Pedales |
|--------|--------|---------|---------|
| Arcade / CMR2 | Colin McRae Rally 2.0, TORCS | 270° | 2 |
| Rally clásico | Richard Burns Rally, Stunt Rally | 540° | 3 |
| Sim / camiones | ETS2, ATS, Assetto Corsa, rFactor | 900° | 3 |
| Drift | VDrift y derivados | 360° | 2 |

Cualquier ajuste manual (bloqueo, skin o pedales) cambia el preset a *Personalizada*. Los detalles y la justificación están en `docs/game-configs.md`.

### Modo mando (juegos sin soporte de volante)

En ⚙️ → **Modo mando** puedes elegir *Volante*, *Gatillos (RT/LT)* o *Sticks (Der.)*. Las dos últimas opciones envían el perfil 4 o 5 y mantienen la pantalla de carreras, pero el PC recibe un **mando Xbox 360**:

| Perfil | Dirección | Gas | Freno |
|--------|-----------|-----|-------|
| 4 – Gatillos | stick izq. X | RT | LT |
| 5 – Sticks | stick izq. X | eje `ABS_RY` | eje `ABS_RX` |

El HUD sigue igual; la etiqueta del indicador de marcha cambia a `MANDO`. Estos perfiles también aparecen en `/admin`.

El volante tiene **retorno al centro** configurables en ⚙️ → *Bloqueo del volante*: al soltar el dedo, el ángulo vuelve a 0 con una transición suave, como un volante real. El giro dibujado se limita a ±135° para que los radios no queden verticales; los grados reales según el bloqueo se muestran en el centro.

### Datos del HUD

- **Marcha:** contador local (`R`, `0`–`6`) derivado de las pulsaciones de `+`/`−`. El protocolo no transmite la marcha del juego, así que no se sincroniza con cambios automáticos del juego.
- **PPS:** paquetes por segundo reales, contados en `_sendPacket()`.
- **Ángulo y presión de pedales:** valores reales enviados al servidor.

### Multi-touch

Los controles usan `Listener` con IDs de pointer independientes, así que puedes **girar + acelerar + frenar simultáneamente** sin que un gesto cancele otro.

---

## Giroscopio

A diferencia de la PWA, la app nativa **no necesita HTTPS** para acceder a los sensores; funciona sobre `ws://`.

1. Pulsa **GYRO OFF** para activarlo.
2. Pulsa **CENTRAR** con el móvil en la postura en la que vas a jugar (apaisado, de pie o inclinado).
3. Inclina lateralmente para girar el volante.

Ajustes disponibles en ⚙️:

| Ajuste | Qué hace |
|--------|----------|
| **Invertir** | Invierte el sentido del giro (útil al rotar el móvil 180° o cambiar de landscape-left a right) |
| **Rango (°)** | Grados de inclinación necesarios para llegar al extremo (15–45°, por defecto 30°) |
| **Suavizado** | Filtro paso bajo que quita saltos (0.05–0.60, por defecto 0.20) |
| **Zona muerta** | Zona central sin respuesta, compartida con la calibración general |

El sensor usado es el **acelerómetro** (inclinación absoluta mediante `atan2`), no el giroscopio de velocidad angular. Por eso el volante **no vuelve al centro solo** al dejar de mover el móvil. La calibración se aplica una sola vez, antes de enviar el paquete.

Si quieres cifrar también el WebSocket, usa `wss://192.168.0.104:8766/ws` (el servidor levanta HTTPS en 8766 si existe el certificado de `scripts/gen-cert.sh`).

---

## Protocolo implementado

| Paquete | Tamaño | Contenido |
|---------|--------|-----------|
| Entrada (`0x01`) | 35 B | magic `MVGP`, seq, botones (uint16), 6 float32: `lx, ly, rx, ry, lt, rt` |
| Perfil (`0x02`) | 10 B | magic `MVGP`, seq, `profile_id` |

Frecuencia de envío: ~62 paquetes/s (cada 16 ms), igual que la PWA.

Perfiles: `0` Xbox 360, `1` Volante, `2` Yoke, `3` Teclado/Ratón.

En el perfil Volante: `lx` = volante, `ly` = acelerador, `rx` = freno, `ry` = embrague; bits `4`/`5` = subir/bajar marcha, bit `1` = freno de mano.

---

## Actualizaciones desde la app

La app consulta `version.json` desde este repositorio al arrancar. Si hay una versión nueva muestra un banner con dos acciones:

- **Ver descarga:** abre la página de releases con el canal nativo `openUrl`.
- **Instalar:** descarga el APK desde `apk_url` y lanza el instalador del sistema con `FileProvider` (canal nativo `downloadAndInstall`). Necesita internet en el móvil y permiso de instalación. Mientras descarga se muestra una **notificación de Android con el porcentaje de progreso** (canal `Actualizaciones`; en Android 13+ se solicita permiso de notificaciones); el hash SHA‑256 se comprueba antes de abrir el instalador.

El workflow publica los APK en la release `v0.5.0` mediante `softprops/action-gh-release`, por lo que la URL de descarga es estable. Para publicar una versión nueva:

1. Subir la versión en `pubspec.yaml` y en `version.json`.
2. Alinear `VERSION` en `server/main.py`.
3. Actualizar `tag_name` en `.github/workflows/build-apk.yml`.
4. `git push`: se genera el APK, se publica la release y los clientes avisan solos.

El panel `/admin` del PC usa el mismo `version.json` y muestra el comando `bash scripts/update.sh` para actualizar el servidor.

### Firma, versionCode e integridad

- La keystore de firma se guarda como secretos de GitHub (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), nunca en el repo. Es PKCS12: contraseña de clave = contraseña de almacén.
- El workflow parchea el `build.gradle.kts` generado con `signingConfigs.release` y usa `apksigner verify --print-certs` para imprimir la huella `4194774f99e7e764ada616dc9ca1939bbb1bbabbdd55965b495ea9e14795e334` en cada build.
- El `versionCode` es `git rev-list --count HEAD` (monótono); el `versionName` se lee de `version.json`. El tag de la release se deriva del mismo archivo.
- Tras compilar, el CI calcula el SHA‑256 del APK arm64, lo escribe en `version.json` y hace commit con `[skip ci]` para no disparar otro build. El canal `downloadAndInstall` compara ese hash antes de instalar.
- Si se pierde o rota la keystore, los usuarios tendrán que desinstalar e instalar de nuevo: no hay forma de conservar la firma anterior.

## Solución de problemas

| Síntoma | Solución |
|---------|----------|
| No conecta | Comprueba que móvil y PC estén en la misma Wi‑Fi y que el firewall permita 8765. |
| "La URL debe empezar por ws://" | Escribe la URL completa, incluido `/ws` al final. |
| El servidor no ve paquetes | Revisa el panel **Diagnóstico** de la app; muestra los errores de WebSocket. |
| El panel no cambia de perfil | Comprueba que el comando JSON `set_profile` llegue al cliente (en el diagnóstico). |
| El giroscopio va al revés | Pulsa **CENTRAR** y activa **Invertir** en ⚙️. |
| El giroscopio tiembla | Sube **Suavizado** o baja **Rango**. |
| GitHub Actions falla en `flutter analyze` | Revisa que no exista `test/` y que `sensors_plus` sea 7.1.1 o superior. |
| GitHub Actions falla al compilar | Comprueba que el workflow use Java 21. |

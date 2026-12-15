# ArtemisStation 3.0

App Android (Kotlin + Jetpack Compose) para luces LED BLE genéricas **BJ_LED_M**.
Color, brillo, 6 escenas, 6 efectos por software, sincronización con la música (micrófono),
temporizador de sueño con atenuación y reconexión automática.

## Subir a GitHub y compilar

```bash
cd ArtemisStation
git init -b main
git add .
git commit -m "ArtemisStation 3.0"
git remote add origin https://github.com/TU_USUARIO/ArtemisStation.git
git push -u origin main
```

Luego, en GitHub: **Actions → ArtemisStation APK → Run workflow**. El APK queda en *Artifacts*.

## Firma estable (recomendado: así actualizas sin desinstalar)

```bash
keytool -genkeypair -v -keystore artemis.jks -alias artemis -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 artemis.jks      # macOS: base64 -i artemis.jks
```

En *Settings → Secrets and variables → Actions* crea:
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (artemis), `KEY_PASSWORD`.
**Guarda artemis.jks y sus claves fuera del repositorio** (el `.gitignore` ya lo excluye); si lo pierdes no podrás actualizar la app.

Para publicar un release con el APK: `git tag v3.0.0 && git push origin v3.0.0`.

## Si el dispositivo no conecta
La app solo escribe en la característica `0000ee02-…`. Si tu tira usa otra, la pantalla de error lista las
características encontradas; añade el UUID correcto en `LedProtocol.WRITE_UUIDS`.

## Estructura
- `LedProtocol.kt` trama BJ_LED_M · `BleController.kt` BLE + cola con throttle "trailing"
- `LedViewModel.kt` estado, efectos, música, temporizador · `AudioAnalyzer.kt` FFT
- `Screens.kt` interfaz · `app/src/test` pruebas unitarias (protocolo, color, FFT)

Licencia: ELK-BLEDOM (base del protocolo original) — si reutilizas su código, respeta su licencia.
Este proyecto está escrito desde cero y no copia código de ese repositorio.

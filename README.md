# Radio Proyección Remote

PWA para controlar RadioBOSS 6.x desde dispositivos conectados a la red ZeroTier.

## Configuración conocida

- RadioBOSS: 6.x
- IP ZeroTier del PC: `192.168.192.79`
- Puerto API: `9000`
- Autenticación: contraseña (no guardar en este repositorio)

## Estado del proyecto

Primera estructura visual publicada en el repositorio:
- Panel de reproducción y canción actual.
- Espacio para la siguiente canción.
- Estado de conexión.
- Formulario para configurar el puente HTTPS.
- Manifest y service worker para instalación PWA.

Los controles todavía no ejecutan comandos. La siguiente etapa es instalar un puente HTTPS en el PC de la radio y probar la lectura de información antes de habilitar acciones.

## Arquitectura de conexión

GitHub Pages entrega la PWA por HTTPS. Los navegadores bloquean las llamadas `fetch()` desde una página HTTPS hacia la API HTTP de RadioBOSS (contenido mixto). Por eso se necesita un pequeño puente HTTPS en el PC de la radio, accesible mediante ZeroTier.

El puente deberá:
1. Escuchar únicamente en la interfaz ZeroTier o limitarse mediante firewall.
2. Mantener la contraseña de RadioBOSS en configuración local fuera del repositorio.
3. Consultar RadioBOSS en `http://127.0.0.1:9000`.
4. Exponer endpoints HTTPS autenticados para la PWA.
5. Validar comandos permitidos y no aceptar URLs arbitrarias.

La API oficial usa `/?pass=PASSWORD&action=playbackinfo` para consultar la reproducción y `/?pass=PASSWORD&cmd=COMMAND` para ejecutar comandos. Referencias:
- [Remote Control API](https://www.manual.djsoft.net/radioboss/en/remote_controlapi.htm)
- [Scheduler commands](https://www.manual.djsoft.net/radioboss/en/scheduler_commands.htm)

## Seguridad

No publicar contraseñas, certificados privados ni archivos de configuración local. La API debe permanecer dentro de ZeroTier y no exponerse directamente a Internet.

## Publicación

Para publicar la PWA: GitHub → Settings → Pages → Deploy from a branch → `main` → `/(root)`.

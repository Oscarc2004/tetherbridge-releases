# TetherBridge

**Comparte el internet móvil de tu celular Android con tu PC Windows o con otro Android en 2 clics — 100% local, sin servidores externos y compatible con todas tus apps.**

[![Descargar Windows v0.2.0](https://img.shields.io/badge/Windows-TetherBridge_v0.2.0-3b82f6?style=for-the-badge&logo=windows)](https://github.com/Oscarc2004/tetherbridge-releases/releases/download/v0.2.0/TetherBridge-Setup-0.2.0.exe)
[![Descargar Android v0.2.0](https://img.shields.io/badge/Android-APK_v0.2.0-10b981?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Oscarc2004/tetherbridge-releases/releases/download/v0.2.0/TetherBridge-v0.2.0-release.apk)
[![Sitio Web](https://img.shields.io/badge/Web_Oficial-tether--bridge.netlify.app-38bdf8?style=for-the-badge)](https://tether-bridge.netlify.app)

> Este repositorio aloja únicamente los instaladores oficiales de **TetherBridge**. El código fuente se mantiene en un repositorio privado.

---

## ¿Qué hace TetherBridge?

TetherBridge crea un **puente virtual de red completo (TCP, UDP y DNS)** directamente entre tu celular y tu PC o segundo Android, sin configurar proxies a mano ni usar servidores intermedios:

- **Funciona con todas tus apps:** navegador, WhatsApp, juegos online, videollamadas, Git, IDEs y herramientas de desarrollo.
- **Modo Wi-Fi Hotspot, USB Tethering y USB ADB (sin Hotspot):** comparte internet por Wi-Fi o directamente por cable USB ADB incluso si tu operador bloquea el Hotspot o tu PC tiene el Wi-Fi apagado (sin root).
- **Autodescubrimiento en red local:** tu PC (u otro Android) detecta el celular automáticamente al instante.
- **Modo Android a Android ("Recibir"):** comparte internet a otro celular Android en 1 clic mediante `VpnService` local (sin root).
- **Modo HTTP opcional (puerto 8080):** comparte fácilmente a Smart TVs, consolas o iPhones sin instalar app.
- **Protección opcional con PIN:** evita que otros equipos en tu Wi-Fi utilicen tu conexión.
- **Reconexión automática, bandeja y auto-actualización:** minimízalo junto al reloj de Windows; si se corta la conexión reconecta solo, y actualiza a nuevas versiones en 1 clic.
- **Interfaz bilingüe (ES / EN):** cambia entre Español e Inglés al instante tanto en Windows como en Android.

---

## Privacidad y seguridad

- **100% local y sin registros:** tu tráfico viaja directo de tu PC a tu celular dentro de tu red local o por cable USB. Nunca pasa por servidores externos.
- **Motor abierto Wintun:** en Windows utiliza el adaptador virtual Wintun (el mismo motor abierto que usa WireGuard).
- **Sin root en Android:** funciona en cualquier Android 8.0+ sin modificar el sistema.

---

## Instalación rápida

### 1. Android (teléfono que comparte o recibe)
1. Descarga **[TetherBridge-v0.2.0-release.apk](https://github.com/Oscarc2004/tetherbridge-releases/releases/download/v0.2.0/TetherBridge-v0.2.0-release.apk)** (`4.6 MB`, Android 8.0+).
2. Instala el APK, enciende tu Hotspot Wi-Fi (o conecta por cable USB) y pulsa **Compartir**.

### 2. Windows 10 / 11 (64-bit)
1. Descarga **[TetherBridge-Setup-0.2.0.exe](https://github.com/Oscarc2004/tetherbridge-releases/releases/download/v0.2.0/TetherBridge-Setup-0.2.0.exe)** (`29.9 MB`, incluye Wintun y ADB integrados).
2. Ejecuta el instalador.
   > **Nota sobre Windows SmartScreen:** al ser un software independiente reciente sin certificado EV corporativo, Windows puede mostrar *"Windows protegió su PC"*. Haz clic en **Más información → Ejecutar de todas formas**.
3. Abre **TetherBridge**:
   - **Modo Wi-Fi / Hotspot:** selecciona el celular detectado y pulsa **Conectar**.
   - **Modo USB ADB (sin Hotspot):** activa *Depuración USB* en tu Android, conecta el cable USB, cambia a **USB ADB** en Windows y pulsa **Conectar**.

---

## Registro de cambios

### v0.2.0
- **Modo USB ADB completo (TCP + UDP sin Hotspot):** comparte datos móviles por cable USB incluso con el Wi-Fi de la PC apagado y sin encender el Hotspot del teléfono (sin root).
- **ADB integrado en el instalador de Windows:** no requiere instalar Android SDK aparte.
- **Auto-actualización en 1 clic:** el cliente de Windows detecta nuevas releases y actualiza silenciosamente.
- **Selector de idioma `ES / EN` en Android:** cambia entre Español e Inglés directamente desde la barra superior sin interrumpir la conexión.

### v0.1.0
- Nueva identidad visual obsidiana con aro degradado cian→azul→esmeralda y visualizador animado del puente en PC y Android.
- Túnel local completo TCP + UDP + DNS en Windows (Wintun) y Android (modo Recibir con `VpnService`).
- Autodescubrimiento LAN, auto-conexión, reconexión automática y bandeja del sistema en Windows.
- Opciones avanzadas plegables (HTTP, PIN, puerto SOCKS5 y DNS) e interfaz bilingüe (ES / EN).
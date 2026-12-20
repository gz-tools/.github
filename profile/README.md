<p align="center">
  <img src="assets/cabecera.png" alt="gz-tools: herramientas pequeñas, rápidas y bonitas. Cada una, con su pájaro." width="100%">
</p>

<p align="center">
  <b>Apps de escritorio ligeras, hechas en Rust.</b><br>
  Sin cuentas, sin anuncios y sin servidores propios. Cada herramienta tiene su pájaro, y todas viven en el mismo nido.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/hecho%20con-Rust-13211d?style=flat-square&logo=rust&logoColor=ffc83d" alt="Hecho con Rust">
  <img src="https://img.shields.io/badge/Windows-13211d?style=flat-square&logo=windows&logoColor=86c8ff" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-13211d?style=flat-square&logo=linux&logoColor=ffc83d" alt="Linux">
  <img src="https://img.shields.io/badge/Android-13211d?style=flat-square&logo=android&logoColor=58cfae" alt="Android">
</p>

<br>

## La bandada

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/gz-tools/gz-downloader"><img src="assets/gz-downloader-icono.svg" width="96" alt="Icono de GZ Downloader"></a>
      <h3>GZ Downloader</h3>
      <sub>LA URRACA</sub>
      <p>Descarga vídeo y audio de vídeos, listas y canales.</p>
      <a href="https://github.com/gz-tools/gz-downloader/releases/latest"><img src="https://img.shields.io/github/v/release/gz-tools/gz-downloader?style=flat-square&label=versi%C3%B3n&color=58cfae&labelColor=13211d" alt="Última versión"></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/gz-tools/gz-drop"><img src="assets/gz-drop-icono.svg" width="96" alt="Icono de GZ Drop"></a>
      <h3>GZ Drop</h3>
      <sub>LA GOLONDRINA</sub>
      <p>Envía archivos entre tus dispositivos de la misma red.</p>
      <a href="https://github.com/gz-tools/gz-drop/releases/latest"><img src="https://img.shields.io/github/v/release/gz-tools/gz-drop?style=flat-square&label=versi%C3%B3n&color=86c8ff&labelColor=13211d" alt="Última versión"></a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/gz-tools/gz-clean"><img src="assets/gz-clean-icono.svg" width="96" alt="Icono de GZ Clean"></a>
      <h3>GZ Clean</h3>
      <sub>EL ALIMOCHE</sub>
      <p>Limpia el disco y desinstala programas en Windows.</p>
      <img src="https://img.shields.io/badge/versi%C3%B3n-muy%20pronto-c3b3ff?style=flat-square&labelColor=13211d" alt="Muy pronto">
    </td>
  </tr>
</table>

<br>

## <img src="assets/gz-downloader-icono.svg" width="32" align="top"> GZ Downloader

<img src="assets/gz-downloader-mascota.png" width="300" align="right" alt="La urraca de GZ Downloader">

**La urraca se lleva al nido lo que le gusta.** Pega un enlace y GZ Downloader descarga el vídeo o el audio, también de listas y canales enteros, con [yt-dlp](https://github.com/yt-dlp/yt-dlp) y FFmpeg por debajo.

- 🎬 Vídeo en **MP4 / MKV** y audio en **MP3, M4A, OGG y OPUS**
- 📋 Cola con pausa, reanudación y cancelación
- 🔔 Sigue listas y canales, y descarga lo nuevo
- ✂️ Quita los patrocinios con SponsorBlock, si quieres
- 🧩 Botón «Descargar con GZ» para Chrome y Edge
- 🔄 Avisa de las versiones nuevas y se actualiza sola

`Windows 10 / 11` · `Linux (.deb, .rpm, AppImage)`

**[⬇ Descargar](https://github.com/gz-tools/gz-downloader/releases/latest)** · [Código](https://github.com/gz-tools/gz-downloader)

<br clear="right">

## <img src="assets/gz-drop-icono.svg" width="32" align="top"> GZ Drop

<img src="assets/gz-drop-mascota.png" width="300" align="right" alt="La golondrina de GZ Drop">

**La golondrina va y vuelve entre tus casas.** Pasa archivos de un dispositivo a otro dentro de tu red, sin cables, sin cuentas y sin servidor.

- ⚡ Carpetas con miles de archivos, rápidas: todo viaja por QUIC sin una petición por archivo
- ⏯️ Si se corta, retoma justo donde lo dejó
- 🔒 Cada bloque se verifica con BLAKE3 y cada dispositivo tiene su huella
- 🙅 Nunca sobrescribe nada: si ya existe, no lo manda dos veces
- 🤝 Habla con **LocalSend**: envía y recibe de sus dispositivos
- 🪶 Ligera, para vivir en la bandeja del sistema

`Windows 10 / 11` · `Linux` · `Android`

**[⬇ Descargar](https://github.com/gz-tools/gz-drop/releases/latest)** · [Código](https://github.com/gz-tools/gz-drop)

<br clear="right">

## <img src="assets/gz-clean-icono.svg" width="32" align="top"> GZ Clean

<img src="assets/gz-clean-mascota.png" width="300" align="right" alt="El alimoche de GZ Clean">

**El alimoche se come lo que sobra.** Un solo `.exe` de pocos megas que hace lo que suelen hacer varios programas pesados.

- 🍩 **Espacio**: escanea el disco entero en segundos y lo muestra en anillos interactivos
- 🧹 **Limpiar**: papelera, temporales, cachés de navegador, restos de Windows Update…
- 📦 **Programas**: desinstala varios a la vez y busca lo que dejan atrás
- 🚀 **Inicio**: decide qué arranca con Windows
- 👯 **Duplicados**: encuentra archivos idénticos y se queda con el original
- 🛟 Papelera de reciclaje, punto de restauración y copia del registro antes de borrar

`Windows 10 / 11` · Sin internet, sin telemetría, sin servicios en segundo plano

**[Código](https://github.com/gz-tools/gz-clean)** · Primera versión, muy pronto

<br clear="right">

<p align="center">
  <img src="https://raw.githubusercontent.com/gz-tools/gz-clean/main/docs/space.png" width="88%" alt="La pestaña Espacio de GZ Clean">
  <br><sub>GZ Clean · la pestaña Espacio</sub>
</p>

<br>

---

<p align="center">
  <img src="assets/nido.png" width="64" alt="El nido de gz-tools"><br>
  <sub>Hechas con <b>Rust</b>, <b>Tauri</b> y <b>Slint</b> · Pronto llegarán más pájaros al nido.</sub>
</p>

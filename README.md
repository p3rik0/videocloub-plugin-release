# VideoCloub Torrent Plugin · Distribución Pública

Distribución pública del paquete **`.vcp`** del plugin externo **`torrent-acquisition`** para **VideoCloub**.

[**Descargar la última versión estable**](https://github.com/p3rik0/videocloub-plugin-release/releases/latest/download/torrent-acquisition.vcp) · [Novedades y compatibilidad](https://github.com/p3rik0/videocloub-plugin-release/releases/latest)

## Actualizar desde VideoCloub

1. En **Ajustes → Plugins**, busca **Búsqueda y Descargas Torrent** y pulsa **Buscar actualizaciones**.
2. Si el botón está desactivado, abre **Actualizaciones → Configurar origen**, escribe `p3rik0/videocloub-plugin-release` y pulsa **Guardar origen y preferencias**. Vuelve a buscar actualizaciones. El canal es público y no necesita token.
3. Pulsa **Actualizar** junto a la versión ofrecida. Comprueba el editor y los permisos antes de confirmar. Puedes activar o desactivar la búsqueda diaria en **Actualizaciones**.

Desde la versión 3.14.0, en **Buscador** o **Actividad**, abre **Añadir descarga manual**. Selecciona un fichero `.torrent` de hasta 8 MiB o pega un magnet, un hash v1 o un enlace HTTPS que ofrezca un único torrent. Pulsa **Revisar descarga** y elige qué vídeos descargar. Al revisar un enlace, el servidor visita la página indicada.

## Videotutorial de descargas

[**Descargar el vídeo en español**](https://raw.githubusercontent.com/p3rik0/videocloub-plugin-release/main/docs/videos/descargas-torrent.mp4) (MP4 · 1080p · 1 min 36 s · 8 MB) · [Subtítulos en español](https://raw.githubusercontent.com/p3rik0/videocloub-plugin-release/main/docs/videos/descargas-torrent.srt)

[![Resultados de búsqueda del cortometraje de ejemplo en el plugin de VideoCloub](docs/videos/descargas-torrent.jpg)](https://raw.githubusercontent.com/p3rik0/videocloub-plugin-release/main/docs/videos/descargas-torrent.mp4)

El vídeo simula la descarga de un cortometraje propio. Utiliza el plugin solo con archivos que tengas derecho a descargar y compartir.

| Minuto | Qué aprenderás |
|---|---|
| 0:02 | Abrir el buscador y elegir idioma y calidad. |
| 0:31 | Comparar versiones por tamaño, resolución y semillas. |
| 0:42 | Iniciar la descarga y comprobar que está en cola. |
| 0:58 | Consultar el progreso en **Actividad**, pausar y reanudar. |
| 1:26 | Revisar el **Historial** y comprobar la importación a la biblioteca. |

Para ver los subtítulos, guarda el MP4 y el SRT juntos con el mismo nombre base y activa la pista de español en tu reproductor.

## Artefactos publicados en Releases

| Artefacto | Descripción | Plataforma |
|---|---|---|
| `torrent-acquisition.vcp` | Plugin de búsqueda federada, motor BitTorrent y adquisición automática | Linux / Windows (arquitectura independiente) |
| `SHA256SUMS.txt` | Sumas SHA-256 de todos los artefactos publicados | Todas |
| `manifest-latest.json` | Manifiesto JSON con versión, tamaño, SHA-256 y URL de descarga | Todas |

## Instalación del plugin (`.vcp`)

1. Descarga `torrent-acquisition.vcp` desde [Releases](https://github.com/p3rik0/videocloub-plugin-release/releases).
2. En **VideoCloub**, abre **Ajustes → Plugins** y arrastra el archivo `.vcp` (VideoCloub verifica automáticamente su `SHA256SUMS` interno).
3. Comprueba la firma de `p3rik0` y revisa los permisos antes de autorizar la instalación.

## Verificación de integridad

La huella SHA-256 de la clave de firma del plugin de `p3rik0` es `37fe3668a85eaded9ec921f3c7ffe03da0399dec8a00694f9f3992f55bf1da9b`. El archivo histórico `release-public.key` corresponde al editor oficial de VideoCloub.

Para comprobar la descarga, guarda [SHA256SUMS.txt](https://github.com/p3rik0/videocloub-plugin-release/releases/latest/download/SHA256SUMS.txt) junto al paquete de la misma versión y ejecuta el siguiente comando en esa carpeta.

```bash
sha256sum -c SHA256SUMS.txt
```

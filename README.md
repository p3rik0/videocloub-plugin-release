# VideoCloub Torrent Plugin · Distribución Pública

Distribución pública del paquete **`.vcp`** del plugin externo **`torrent-acquisition`** para **VideoCloub**.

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
3. El auto-actualizador viene preconfigurado con `p3rik0/videocloub-plugin-release` (canal público, sin necesidad de token).

## Verificación de integridad

```bash
sha256sum -c SHA256SUMS.txt
```

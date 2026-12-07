# VideoCloub Torrent Plugin · Distribución Pública

Distribución pública del paquete **`.vcp`** del plugin externo **`torrent-acquisition`** para **VideoCloub**.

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

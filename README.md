# VideoCloud Plugins · Distribución Oficial

Distribución pública de paquetes de plugins (`.vcp`) y binarios estáticos del sidecar `videocloud-p2p-daemon` para **VideoCloud**.

## Contenido de cada Release

| Artefacto | Descripción | Plataformas |
|---|---|---|
| `p2p-libraries.vcp` | Plugin de Bibliotecas Privadas Descentralizadas (P2P) | Linux / Windows (arquitectura independiente) |
| `torrent-acquisition.vcp` | Plugin de búsqueda y descargas Torrent | Linux / Windows (arquitectura independiente) |
| `videocloud-p2p-daemon-linux-amd64` | Sidecar `go-libp2p` estático | Linux `x86_64` |
| `videocloud-p2p-daemon-linux-arm64` | Sidecar `go-libp2p` estático | Linux `arm64` (Raspberry Pi 4/5, servidores ARM64) |
| `videocloud-p2p-daemon-windows-amd64.exe` | Sidecar `go-libp2p` estático | Windows 10/11 `x64` |
| `videocloud-p2p-daemon-windows-arm64.exe` | Sidecar `go-libp2p` estático | Windows `arm64` |
| `SHA256SUMS.txt` | Sumas SHA-256 de todos los artefactos | Todas |
| `manifest-latest.json` | Manifiesto JSON con versiones, hashes y URLs | Todas |

## Instalación de plugins (`.vcp`)

1. Descarga el paquete `.vcp` desde [Releases](https://github.com/pericorl-tech/videocloud-plugin-release/releases).
2. En VideoCloud, abre **Ajustes → Plugins** y arrastra el archivo `.vcp` (VideoCloud verifica automáticamente su `SHA256SUMS` interno).
3. Para actualizaciones automáticas desde este repositorio público, configura el repositorio de actualizaciones del plugin a `pericorl-tech/videocloud-plugin-release`.

## Instalación del sidecar P2P (`videocloud-p2p-daemon`)

### Linux (`amd64` y `arm64`)

```bash
bash installer-linux/install-p2p-daemon.sh
```

### Windows (`amd64` y `arm64`)

```powershell
powershell -ExecutionPolicy Bypass -File .\installer-windows\install-p2p-daemon.ps1
```

## Verificación de integridad y firma Ed25519

Cada release incluye `release-public.key`, `SHA256SUMS.txt.sig` y `manifest-latest.json.sig` firmados con Ed25519:

```bash
openssl pkeyutl -verify -pubin -inkey release-public.key -rawin \
  -in SHA256SUMS.txt -sigfile <(base64 -d SHA256SUMS.txt.sig)
sha256sum -c SHA256SUMS.txt --ignore-missing
```

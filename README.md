# Scoop bucket for KGet

[KGet](https://github.com/davimf721/KGet) is a download manager for HTTP, FTP, SFTP, torrents,
video sites and AI models, with a command line tool and a desktop app.

## Install

```powershell
scoop bucket add kget https://github.com/davimf721/scoop-kget
scoop install kget
```

This installs `kget` (on PATH) and the desktop app (Start menu, Scoop Apps, "KGet").

## Update

```powershell
scoop update kget
```

## Notes

- This package does not register `kget://` links, which the browser extension uses. For those,
  install with winget (`winget install davimf721.KGet`) or the `.msi` from the
  [releases](https://github.com/davimf721/KGet/releases/latest).
- The manifest comes from the KGet release: each release attaches it in
  `KGet-<version>-package-manifests.tar.gz`.

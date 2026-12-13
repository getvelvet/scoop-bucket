# Velvet Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for [Velvet](https://getvelvet.tv) (`velvet-brain` for Windows 10/11 `x64`).

## Install

```powershell
scoop bucket add velvet https://github.com/getvelvet/scoop-bucket
scoop install velvet/velvet
```

## Initialize & run

```powershell
velvet-brain init
velvet-brain service install
```

## Upgrade

```powershell
scoop update velvet
```

## Notes

- Core Wasm plugins are refreshed into `%LOCALAPPDATA%\Velvet\plugins` on install and upgrade; user-installed companion plugins in that folder stay intact.
- `bucket/velvet.json` is generated and updated automatically from stable releases of [`getvelvet/velvet`](https://github.com/getvelvet/velvet).
- Issues and pull requests are tracked in [`getvelvet/velvet`](https://github.com/getvelvet/velvet/issues).

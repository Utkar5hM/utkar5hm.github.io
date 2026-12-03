---
title: Find what is using a port
date: '2026-12-03'
description: "One command each for Linux, macOS and Windows."
note_type: snippet
---

Replace `8080` with the port you care about.

## Linux

```bash
sudo ss -ltnp 'sport = :8080'
```

`-l` shows listening sockets, `-t` TCP, `-n` numeric ports, and `-p` the owning process.

## macOS

```bash
sudo lsof -nP -iTCP:8080 -sTCP:LISTEN
```

## Windows (PowerShell)

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen |
  ForEach-Object { Get-Process -Id $_.OwningProcess }
```

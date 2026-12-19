# Security Policy — ROBO STREAM DECK

**Version:** 2.0.0

## 1. Network Binding & Isolation
- The built-in HTTP server binds strictly to loopback (`127.0.0.1:4567`) and is **not** exposed to your LAN or the public internet.
- OBS WebSocket connections target `127.0.0.1` only and support **OBS WebSocket v5 SHA-256 authentication**.

## 2. Local Secret Protection
- Sensitive credentials (`youtubeApiKey`, OAuth tokens) are encrypted at rest via **Windows DPAPI** (`win_dpapi.py`) tied to your Windows user account.
- Exported JSON backups automatically exclude `youtubeApiKey` and `obsPassword`.

## 3. Safe Media & Input Handling
- Uploaded sponsor logos, giveaway images, and soundboard clips are stored locally with sanitized filenames and size limits.
- Path traversal is blocked on all static/media file routes.

## 4. Reporting a Vulnerability
If you discover a security issue, please report it responsibly via the project's GitHub repository security tab or issue tracker without publicly disclosing active exploits.

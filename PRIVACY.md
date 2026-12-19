# Privacy Policy — ROBO STREAM DECK

**Effective Date:** December 19, 2026  
**Version:** 2.0.0

## 1. Local-First Architecture (No Telemetry)
ROBO STREAM DECK runs locally on your Windows PC (`127.0.0.1:4567`). We do **not** operate any remote tracking servers, analytics, telemetry, or cloud databases. Your settings, goals, supporter lists, uploaded images, and soundboard clips stay on your machine under `%APPDATA%\ROBO-Deck`.

## 2. Credentials & Encryption
- **YouTube API Key & OAuth Tokens:** Stored locally on your PC and protected using Windows DPAPI (`CryptProtectData`).
- **OBS WebSocket Password:** Read locally from your OBS configuration or stored locally in `%APPDATA%\ROBO-Deck`.
- **Backup Exports (`Export JSON`):** Your private `youtubeApiKey` and `obsPassword` are **automatically stripped** from exported backup files so you can share or back up your layout safely.

## 3. Third-Party Services (Optional)
If you configure a YouTube Data API v3 Key or sign in via YouTube OAuth:
- The app communicates directly from your PC with Google/YouTube APIs (`googleapis.com` / `accounts.google.com`) solely to read live chat, subscriber/like counts, and post/pin bot or poll messages you enable.
- Usage is subject to [Google's Privacy Policy](https://policies.google.com/privacy) and [YouTube Terms of Service](https://www.youtube.com/t/terms).

## 4. Uninstallation
Uninstalling ROBO STREAM DECK removes the application binaries. You may optionally remove `%APPDATA%\ROBO-Deck` and OBS scene sources at any time.

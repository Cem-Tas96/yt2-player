# yt2-player

Statische Remote-HTTPS-Player-Seite für die YouTube-2.0-Ansicht der lokalen Box-App.

**Warum:** YouTube-IFrames rendern im Android-WebView schwarz (nur Ton), wenn die Elternseite von
einer lokalen Origin (`http://127.0.0.1` / lokale IP) kommt. Diese Seite wird von einer echten
`https://`-Origin (GitHub Pages) ausgeliefert und als iframe eingebettet → das Video rendert normal.

**Nutzung:** `player.html?v=<VIDEO_ID>` als iframe einbetten; steuern per `postMessage`:

- App → Player: `{ __yt2cmd:1, cmd:'play'|'pause'|'seek'|'rate'|'mute'|'unmute'|'load', arg, v }`
- Player → App: `{ __yt2:1, evt:'ready'|'state'|'time'|'error', … }`

Keine Secrets, kein Build — reines statisches HTML.

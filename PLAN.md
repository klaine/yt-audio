# yt-audio: implementation plan

A web app hosted on GitHub Pages. You paste a YouTube link and it:

1. **plays the audio only** in the browser, with lock-screen and media-key controls,
2. **casts the audio** to Google Cast audio devices such as the **WiiM Ultra**, Google/Nest speakers and speaker groups. Browsers without Cast support, such as iPhone/Safari and Firefox, can still send it to the WiiM through the relay's "Play on device" feature (UPnP/DLNA), because the WiiM Ultra has **no AirPlay**,
3. **saves the audio** as a file (`.m4a`, with optional `.mp3`) or into an offline library inside the app.

---

## 1. The constraint to plan around

A page on `*.github.io` that does everything in the browser, with no server, can't do jobs 1–3 for an arbitrary YouTube link:

| Problem | Why the browser alone can't solve it |
|---|---|
| **CORS** | YouTube's player API (`youtubei/v1/player`) and the watch pages don't allow cross-origin reads, so a github.io page can't fetch the data that lists the stream URLs. YouTube.js, the main JS client, says outright that browser use needs your own proxy. |
| **Stream-URL protection** | `googlevideo.com` audio URLs need signature and `n`-parameter deciphering (which means running YouTube's player JS), **PO tokens** (now tied to each video ID), and they are **locked to the IP** that requested them. These rules change every few weeks. yt-dlp keeps up with them; a hand-written browser extractor wouldn't. |
| **Casting** | A Cast device fetches the media URL **itself**. The URL has to work from the device's network and IP, and the device can't use `blob:` URLs or send auth headers. |
| **Datacenter IPs** | YouTube heavily bot-checks cloud IPs ("Sign in to confirm you're not a bot"), so a free Cloudflare Worker or VPS proxy breaks often. |

**Decision:** split the work in two.

- **`web/`**: the whole UI, playback, casting, downloads and offline library. It is static and client-side, deployed to **GitHub Pages**.
- **`relay/`**: a small private **companion relay** (Docker: yt-dlp + ffmpeg + a PO-token provider). It runs **on your home network** (a Raspberry Pi, NAS or always-on PC) and is published over HTTPS with Cloudflare Tunnel or Tailscale Funnel. Because it uses your home IP, YouTube treats it like a normal household. The WiiM sits on the same network, and one signed URL works for the browser `<audio>` element, the Cast device and downloads.

The web app has a pluggable **source** layer, so it still does something without the relay:

| Source | Setup | Play audio | Cast to WiiM | Save | Reliability |
|---|---|---|---|---|---|
| **Relay** (recommended) | Run one Docker container | ✅ | ✅ | ✅ m4a / mp3 | High, kept current by yt-dlp updates |
| **Invidious instance API** | Enter an instance URL | ✅ | ⚠️ only if the instance proxies the audio | ✅ m4a | Low, public instances get blocked or go away |
| **YouTube embed** (fallback) | None | ⚠️ small visible player, no background play | ❌ | ❌ | High, but limited |

---

## 2. Architecture

```
 ┌──────────────────────── Browser (GitHub Pages, PWA) ────────────────────────┐
 │  Paste / Share-target ─► URL parser ─► Source (relay | invidious | embed)   │
 │                                             │                               │
 │              ┌──────────────────────────────┼────────────────────┐          │
 │              ▼                              ▼                    ▼          │
 │     <audio> + Media Session        Cast Web Sender SDK     Save: download / │
 │     (local playback)               (Default Media Rcvr)    OPFS library     │
 └──────────────┬──────────────────────────────┬───────────────────┬──────────┘
                │ signed URL                   │ signed URL        │ signed URL
                ▼                              ▼                   ▼
        ┌────────────── Relay (home server, HTTPS via tunnel) ─────────────┐
        │  /api/info  ─► yt-dlp -j (metadata, formats)                      │
        │  /a/:id.m4a ─► yt-dlp download → disk cache → Range-capable serve │
        │  /a/:id.mp3 ─► ffmpeg transcode (cached)                          │
        │  PO-token provider sidecar · nightly yt-dlp self-update           │
        └──────────────────────────────────────────────────────────────────┘
                ▲
                │ fetches the same URL directly
        ┌───────┴────────┐
        │  WiiM Ultra    │  (Google Cast built-in)
        └────────────────┘
```

### Key design choice: one signed URL for every consumer
`<audio>`, the Cast device and `<a download>` can't send an `Authorization` header. So:

1. The web app calls `GET /api/info?id=…` with `Authorization: Bearer <relay key>`. The key is stored in `localStorage`.
2. The relay returns metadata plus **HMAC-signed, expiring URLs**, for example `https://relay.example.com/a/dQw4w9WgXcQ.m4a?exp=…&sig=…`.
3. The same URL is used for local playback, for `MediaInfo.contentId` when casting, and, with `&dl=1`, for downloads.

The relay is therefore never an open proxy, and the Cast device needs no credentials.

---

## 3. Web app (`web/`)

**Stack:** Vite + TypeScript, no UI framework (or Preact if the UI grows), Vitest for unit tests. A PWA built with a manifest, a small service worker and a `share_target`.

### 3.1 Modules
```
web/
  index.html
  public/  manifest.webmanifest, icons/, sw.js
  src/
    main.ts
    url.ts               # YouTube URL → { videoId, startSeconds, playlistId }
    settings.ts          # source choice, relay URL + key, preferred format
    sources/
      types.ts           # interface AudioSource { resolve(id): Promise<ResolvedAudio> }
      relay.ts
      invidious.ts
      embed.ts           # YouTube IFrame API fallback
    player/
      controller.ts      # one state machine: idle → loading → playing/paused, local vs remote
      local.ts           # <audio> element + Media Session API
      cast.ts            # Cast SDK wrapper (CastContext, RemotePlayer)
      lan.ts             # "Play on device" via the relay (UPnP/DLNA renderers, e.g. WiiM) for non-Chrome browsers
      airplay.ts         # Safari AirPlay picker: for other AirPlay speakers only (WiiM Ultra has no AirPlay)
    library/
      downloads.ts       # file download (Content-Disposition / File System Access API)
      offline.ts         # OPFS store + IndexedDB index for offline playback
      history.ts         # recent items (localStorage)
    ui/                  # small components: input bar, now-playing card, cast / play-on-device buttons, library list
```

### 3.2 Link input
- Accept every common URL form: `youtube.com/watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, `/embed/`, `music.youtube.com`, `m.youtube.com`, plus `t=`/`start=` timestamps (`1h2m3s` and seconds). Also accept a bare 11-character ID.
- A **Paste** button (`navigator.clipboard.readText()`), and auto-detect on drop or paste.
- **Android share target:** with the PWA installed, *Share → yt-audio* from the YouTube app opens the app with the link and starts playback.
- Metadata (title, channel, duration, thumbnail) comes from the relay's `/api/info`. Without the relay, the app falls back to `noembed.com` oEmbed (CORS-enabled) and the thumbnail `https://i.ytimg.com/vi/<id>/hqdefault.jpg`.

### 3.3 Local audio playback
- A hidden-chrome `<audio preload="metadata">` element with custom controls: play/pause, seek bar, ±10 s, speed (0.75–2×), volume.
- **Media Session API:** title, artist, artwork, and `play`/`pause`/`seekto`/`seekbackward`/`seekforward` handlers. These give lock-screen and Bluetooth/media-key controls and keep background playback working on Android.
- Resume position per video, saved to `localStorage` (useful for long podcasts).
- Optional: a queue and history list.

### 3.4 Casting to Chromecast-audio devices (WiiM Ultra)
The **Google Cast Web Sender SDK** with the **Default Media Receiver**. No custom receiver and no Cast developer registration are needed.

```ts
// load: https://www.gstatic.com/cv/js/sender/v1/cast_sender.js?loadCastFramework=1
window.__onGCastApiAvailable = (ok) => {
  if (!ok) return;                                    // non-Chrome browser → hide cast UI
  cast.framework.CastContext.getInstance().setOptions({
    receiverApplicationId: chrome.cast.media.DEFAULT_MEDIA_RECEIVER_APP_ID,
    autoJoinPolicy: chrome.cast.AutoJoinPolicy.ORIGIN_SCOPED,
  });
};

async function castCurrent(track) {
  const session = cast.framework.CastContext.getInstance().getCurrentSession();
  const info = new chrome.cast.media.MediaInfo(track.streamUrl, 'audio/mp4');
  info.streamType = chrome.cast.media.StreamType.BUFFERED;
  const md = new chrome.cast.media.MusicTrackMediaMetadata();
  md.title = track.title; md.artist = track.author;
  md.images = [new chrome.cast.Image(track.thumbnail)];
  info.metadata = md;
  const req = new chrome.cast.media.LoadRequest(info);
  req.currentTime = localAudio.currentTime;          // hand off position
  req.autoplay = true;
  await session.loadMedia(req);
}
```

- Use the `<google-cast-launcher>` button. The device picker lists the WiiM Ultra, Nest speakers and **speaker groups** (multi-room).
- **Handoff:** when a session starts, pause local playback, load the media at the current position, and switch controls to `RemotePlayer`/`RemotePlayerController` (play/pause, seek, volume). When the session ends, resume locally at the remote position.
- **Format:** default to **AAC in MP4 (itag 140, ~128 kbps)**, the most widely supported Cast audio format. Offer **Opus/WebM (itag 251, ~130–160 kbps VBR)** as a quality option once tested on the WiiM.
- **Browser support:** the Cast SDK works only in **Chrome on desktop and Android**. On other browsers, hide the Cast button and show a hint.
- **iPhone / Safari / Firefox:** the Cast SDK isn't available, and the **WiiM Ultra does not support AirPlay**; WiiM says the hardware can't gain it by firmware update. Instead, the relay offers **"Play on device"**:
  - The relay is on the same LAN as the WiiM, so it can discover **UPnP/DLNA media renderers** (SSDP), including the WiiM.
  - It tells the chosen renderer to play the relay's own audio URL (`AVTransport SetAVTransportURI` + `Play`, with DIDL-Lite title, artist and art metadata).
  - The web app only calls relay endpoints, so this works from **any browser**, and it also covers non-Cast DLNA renderers.
  - Alternative for WiiM/LinkPlay devices: the device's local HTTP API (`/httpapi.asp?command=setPlayerCmd:play:<url>`, `getPlayerStatus`, seek and volume). It is simpler than UPnP but specific to the vendor. Verify both methods on the Ultra in M3.
  - Trade-off: no automatic position handoff in v1. The relay starts the device at the browser's current position (UPnP `Seek`) and stops local playback.
- **AirPlay (optional):** keep `x-webkit-airplay="allow"` on the `<audio>` element and an AirPlay button (`audio.webkitShowPlaybackTargetPicker()`) for users who own AirPlay speakers. The button is not a route to the WiiM Ultra; some other WiiM models (Mini, Pro, Pro Plus, Amp) do support AirPlay 2.
- **Android alternative:** the Remote Playback API (`audio.remote.prompt()`) as a fallback when the SDK fails to load.

### 3.5 Saving audio
| Action | How |
|---|---|
| **Download .m4a** (original, no re-encode) | Link to the signed URL with `&dl=1`. The relay sends `Content-Disposition: attachment; filename="<Title> - <Channel>.m4a"`. Cross-origin `<a download>` ignores the filename, so the header does the work. |
| **Download .mp3** | Signed `/a/:id.mp3` URL. The relay transcodes once with ffmpeg (`-q:a 2`), embeds title, artist and cover art, and caches the result. |
| **Save to app (offline)** | `fetch()` the signed URL, stream it into **OPFS** (`navigator.storage.getDirectory()`), and keep the metadata index in IndexedDB. Request `navigator.storage.persist()`. The Library view plays these items offline via `blob:` URLs. They can't be cast, because the Cast device can't reach the browser's storage, so casting uses the relay URL again. |
| **Without the relay** (Invidious mode) | Client-side fetch to a blob, then save. MP3 conversion is possible with single-threaded `ffmpeg.wasm`. The multi-threaded build needs COOP/COEP headers, which GitHub Pages can't set. |

### 3.6 Settings screen
- Source: Relay / Invidious / Embed only
- Relay base URL + key, with a **Test connection** button that calls `/health` and an authed `/api/info` on a known video
- Preferred format: m4a (AAC) / webm (Opus)
- Clear cache and library, show storage usage

### 3.7 GitHub Pages deployment
- `.github/workflows/pages.yml`: on push to `main`, build `web/` with `vite build --base=/yt-audio/` and deploy with `actions/upload-pages-artifact` + `actions/deploy-pages`.
- Pages is served over HTTPS, which the Cast SDK, the service worker and the clipboard API all require.

---

## 4. Companion relay (`relay/`)

**Stack:** a Node 22 + Hono (or Python FastAPI) HTTP service that wraps the **yt-dlp CLI**. The CLI is easy to update in place. Docker Compose services:

- `relay`: the API plus `yt-dlp` and `ffmpeg`. Use `network_mode: host` so SSDP multicast discovery of LAN devices works.
- `pot-provider`: a yt-dlp PO-token provider, such as the BgUtils provider (`bgutil-ytdlp-pot-provider`) and its plugin
- `tunnel`: `cloudflared` (Cloudflare Tunnel), or use Tailscale Funnel instead

### 4.1 Endpoints
| Method & path | Auth | Purpose |
|---|---|---|
| `GET /health` | none | Liveness check plus the yt-dlp version |
| `GET /api/info?id=` | Bearer key | `yt-dlp -J` → `{ id, title, author, duration, thumbnail, formats[], streamUrl, mp3Url, expiresAt }` |
| `GET /a/:id.m4a?exp&sig[&dl=1]` | HMAC signature | Serves cached audio with full **HTTP Range** support (seeking on the browser and the Cast device), `Accept-Ranges`, correct `Content-Type`, `Access-Control-Allow-Origin: *` |
| `GET /a/:id.webm?…` | HMAC | Opus variant |
| `GET /a/:id.mp3?…` | HMAC | ffmpeg transcode with tags and cover, cached |
| `GET /api/renderers` | Bearer key | LAN devices found by SSDP (UPnP `MediaRenderer:1`), e.g. the WiiM Ultra: `{ id, name, model, protocols }` |
| `POST /api/renderers/:rid/play` | Bearer key | `{ videoId, format, startSeconds }` → relay sends the signed audio URL to the device (UPnP AVTransport or WiiM HTTP API) |
| `POST /api/renderers/:rid/{pause,resume,stop,seek,volume}` | Bearer key | Remote control; `GET /api/renderers/:rid/status` for position and state (polled by the app) |

### 4.2 Behaviour
- **v1: download, then serve.** `yt-dlp -f 140 -o cache/<id>.m4a <url>` and serve the file. A 4-minute track is about 4 MB and arrives in seconds; seeking and casting just work, and yt-dlp handles PO tokens, chunking and throttling.
- **v2: faster start for long videos.** Serve the growing file while yt-dlp is still writing it, or proxy ranged requests to the resolved googlevideo URL. This is an optimisation only.
- **Deduplicate** concurrent requests for the same ID with a single in-flight download.
- **Disk cache:** LRU with a size cap (for example 5 GB) and a TTL.
- **Keep yt-dlp current:** at container start and nightly, run `yt-dlp -U --update-to nightly` (YouTube breakage is common).
- **CORS:** `/api/*` allows only the Pages origin (`https://<user>.github.io`); the `/a/*` media routes allow `*` (the signature protects them).
- **Rate limit** per key. Log errors without logging the key.
- **Out of scope for v1:** private, members-only and age-restricted videos (these need cookies), and live streams (HLS; candidate for v2, which the Default Media Receiver can play).

### 4.3 Exposing it over HTTPS
The GitHub Pages site is HTTPS, so the relay must be HTTPS too; plain `http://192.168.x.x` would be blocked as mixed content, and Chrome also gates local-network requests from public sites. The options, from simplest:

1. **Tailscale Funnel**: free HTTPS on `*.ts.net`, no domain needed.
2. **Cloudflare Tunnel**: needs a domain on Cloudflare; no open ports.
3. A reverse proxy (Caddy) on a port-forwarded home IP with Let's Encrypt.

Cloud hosting (VPS, Fly.io, Cloudflare Workers) is **not recommended**: datacenter IPs trigger YouTube bot checks and need account cookies, which puts the account at risk.

---

## 5. Milestones

| # | Deliverable | Done when |
|---|---|---|
| **M0** | Repo scaffold: `web/` (Vite+TS), `relay/`, Pages workflow, lint and test | An empty app is live at `https://<user>.github.io/yt-audio/` |
| **M1** | URL parser (with tests), oEmbed metadata, **embed fallback** source | Pasting any YouTube link form shows the title and art and plays via the embed |
| **M2** | **Relay v1** (Docker: yt-dlp + ffmpeg + PO provider + tunnel), signed URLs, Range serving; web Relay source, `<audio>` player, Media Session | Audio-only playback with seeking and lock-screen controls on desktop and Android |
| **M3** | **Cast** (Default Media Receiver, handoff, remote controls, speaker groups) and relay **"Play on device"** (UPnP/DLNA, WiiM HTTP API) | Playback moves to the **WiiM Ultra** and back without losing position (Cast); iPhone can start playback on the WiiM (Play on device) |
| **M4** | **Save**: m4a download, mp3 transcode download, OPFS offline library | Files open in a normal player with correct tags; the library plays offline |
| **M5** | PWA polish: install, share target, history and queue, settings test button, error messages | *Share → yt-audio* from the YouTube app on Android plays straight away |
| **M6** (optional) | Invidious source, playlists, Opus default, live/HLS, growing-file streaming | Covered by the matrix below |

### Test matrix (manual, for M3–M5)
| Sender | Target | Expectation |
|---|---|---|
| Chrome desktop (Win/Mac/Linux) | WiiM Ultra (Cast) | Plays, seek and volume sync, handoff back |
| Chrome Android (installed PWA) | WiiM Ultra (Cast) | Same, plus notification controls |
| Chrome | Nest/Google speaker group | Multi-room playback |
| Safari iOS / macOS | WiiM Ultra (Play on device via relay) | Device list shows the WiiM; playback, pause and stop work |
| Any browser | Other DLNA renderer | Same as above |
| Firefox | n/a | Cast button hidden; local play and save still work |

Automated tests: Vitest for `url.ts`, the signature helper and the player state machine; a relay integration test against a Creative Commons test video (health → info → ranged GET returns `206`).

---

## 6. Risks and mitigations

| Risk | Mitigation |
|---|---|
| YouTube changes break extraction | All extraction lives in yt-dlp on the relay; nightly self-update; `/health` shows the version; the web app shows a clear "relay needs update" message on extraction errors |
| PO tokens / SABR-only formats | PO-token provider sidecar; yt-dlp picks working clients; relay stays on a residential IP |
| Cast format not accepted by WiiM | Default to AAC/m4a; Opus only as an opt-in after testing |
| Cast SDK is Chrome-only, and WiiM Ultra has no AirPlay | Relay-driven "Play on device" (UPnP/DLNA or WiiM HTTP API) from any browser; Remote Playback API on Android; still plays locally everywhere |
| UPnP/WiiM API differences between firmware versions | Implement UPnP AVTransport first (standard), WiiM HTTP API as a fallback; a test button for each in Settings |
| Relay abuse if the URL leaks | Bearer key for `/api`, HMAC-signed expiring media URLs, rate limit, origin-restricted CORS |
| Mobile background playback | `<audio>` + Media Session (YouTube embeds pause in the background, one reason the embed is only a fallback) |

## 7. Legal and terms of service
YouTube's Terms of Service forbid downloading content unless YouTube offers a download option or you have the rights holder's permission. The YouTube API policies also forbid separating audio from video and hiding the embedded player. So:
- Build this as a **personal tool**. Keep the relay private (key-protected), and don't run it as a public service.
- Saving is meant for content you own, Creative Commons or public-domain material, or where local law permits it.
- Keep the extraction code in the relay (yt-dlp) rather than in the public Pages bundle. YouTube Premium and YouTube Music are the official routes to background play and casting.

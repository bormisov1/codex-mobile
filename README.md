# Modex

A React Native (Expo SDK 57, TypeScript) companion for the existing Codex WebUI HTTP service. It supports both Codex and Kimi Code through the same server, password, and private connection. It uses the service on port 4545; it does not run Codex or Kimi on the device. The adaptive interface has a persistent thread sidebar and wide conversation on desktop, and a thread drawer and compact conversation on smaller screens. The [ChatGPT App Store page](https://apps.apple.com/us/app/chatgpt/id6448311069) was used only as general mobile layout direction.

## Connect

1. Make the Codex WebUI server reachable from the phone at a stable origin. For direct Tailscale access, bind `HOST` to the server's Tailscale IP and enter `http://<Tailscale-IP>:4545` in the app; the VPN encrypts that private route. The default `127.0.0.1:4545` works only on the server machine. If using an HTTPS reverse proxy instead, set the server's `PUBLIC_ORIGIN` to that exact pathless HTTPS origin.
2. Build a development client (`npm run ios` or `npm run android`). Android can also use an EAS build. Expo Go cannot load the native cookie and speech modules.
3. Enter the full server origin and WebUI password on the sign-in screen. If an HTTPS reverse proxy uses HTTP Basic Auth, also enter its username and password. The native app saves the address and credentials in iOS Keychain or Android Keystore through Expo SecureStore; iOS requires a device passcode. The server-issued HttpOnly session cookie stays in the native cookie store. Signing out clears saved passwords, but locally saved drafts and other app state remain. The browser preview does not persist credentials.
4. Tap the **Codex ▾ / Kimi ▾** switcher in the status bar above the chat (or **Prefs → Agent provider**) to switch agents at any time. Each provider has its own thread list and active work, so switching away from Codex never alters existing Codex threads. Kimi uses the Kimi Code login already configured on the server; its loopback bearer token never reaches the app.

Every write, including login, sends the exact configured `Origin`. Authenticated JSON, SSE, image, and download requests send the native session cookie. The server does not support browser CORS access from another origin. iOS ATS and Android cleartext traffic are enabled so a local HTTP development host can be reached; use a private Tailscale route or private HTTPS reverse proxy for normal operation. Avoid exposing this full-machine Codex service to the public Internet.

HTTP Basic Auth credentials are sent only to HTTPS server origins. There is currently no app PIN prompt or app-level encryption of drafts, queues, diagnostics, or cached files. AsyncStorage is unencrypted; a device passcode protects the device as a whole, but the app does not require one again when opened. On iOS, saved credentials stay on this device and are removed if the device passcode is removed. See [Local data and PIN security](SECURITY.md) before storing sensitive text in drafts or diagnostics.

## Development

Use Node 20.19.4+ or 22.13+ (the installed React Native engine minimum), then:

```sh
npm ci --include=dev
npm run typecheck
npm test
npm run doctor
npm run start
```

### Local browser preview

The browser build renders the same app with React Native Web. At desktop widths it shows the thread list beside the conversation; narrower browser windows use the compact layout. Its local server sends API requests through a loopback proxy to the existing WebUI service. From this project folder, run:

```sh
npm ci --include=dev
npm run build:web
npm run preview:web
```

Open `http://127.0.0.1:8085` or `http://localhost:8085` on the same PC and enter the existing Codex WebUI password. The server address is preset because browser cookies and the service's origin check require same-origin requests. The preview binds only to `127.0.0.1`; set `CODEX_BACKEND_ORIGIN` before starting the preview if the WebUI service is on another local origin, and set `PREVIEW_PORT` to change the browser port. Browser speech recognition and notifications depend on browser support and permissions; file sharing falls back to a download. Rebuild with `npm run build:web` after changing app code, then refresh the tab.

`npm run ios` uses the checked-in Xcode project; `npm run android` generates the Android project and runs locally. `npm run start` targets the development client. Build and store submission steps are in [BUILD_AND_RELEASE.md](BUILD_AND_RELEASE.md). The iOS bundle ID is `com.prototypebyai.modex`; before Android submission, choose its final package ID. Keep Apple signing keys, `EXPO_TOKEN`, the WebUI password, and AMT keys outside the repository.

## Interface and server behavior

- Sign in/out; server URL; workspace selection; saved active thread and per-thread drafts.
- Search, pin, select, archive, restore, paginate, and refresh sessions. A short left swipe reveals the archive/restore action; a longer left swipe performs it. Long press enters selection mode.
- Read durable turns and render Markdown, local/data images, commentary, and tool activity. SSE streams live text, plans, tool/output updates, requests, and active-thread state. On SSE connect/reconnect, foreground, running-turn polling, and turn completion, the app reads the thread again because SSE has no replay IDs.
- Send messages with explicit restrictive/moderate/YOLO permission mode; **moderate is the default**. Choose reasoning effort and a per-workspace system prompt. Pick up to ten files (25 MiB each), upload as base64, preview images, dictate in Auto/Russian/English, stop a turn, and queue or interrupt and send while Codex works. In the browser, Escape stops the active turn in the open thread, like the Stop button. Messages queued in the same thread send in the order they were added, including when a later message interrupts the active turn. If one send fails, later messages in that thread wait until it is retried or removed.
- `/` command list, including the WebUI's available commands and labeled CLI-only commands. Copy the latest reply, export Markdown through the native share sheet, browse/download authenticated gallery files, view usage and activity, optional completion notifications, and optional AMT status/key/tools.
- Per-thread automatic retry after a reported rate-limit reset. It is opt-in, persisted locally, and runs while the app process is active. The server must report a reset time. Failed work with attachments is retained from a send error; a failed turn reconstructed solely from server history can recover text but not the original upload records.

## Known service and native limits

The WebUI proxy only accepts `{decision}` for server-initiated requests. Command and file approvals work through the mobile approval sheet. Requests that need structured answers, such as `tool/requestUserInput` or permission grants, cannot be answered correctly through this server API; the app displays the request and directs the user to the Codex CLI instead of presenting a false approval action. Codex tools execute on the host; the app has no direct shell, MCP, web-search, or file-change API.

The gallery is for browsing and sharing; selecting a gallery item does not attach it to the composer, matching the current WebUI. Native file picking replaces browser drag/drop and pasted files. Completion notifications require the app process to be running. Automatic rate-limit retry is persisted and executed by a compatible server, so it can resume while the phone is off. A local mobile build and an authenticated device session are still needed to verify cookie handling, SSE lifecycle, speech recognition, image loading, and OS notifications on both platforms against the deployed server. The included checks cover TypeScript, pure protocol/history behavior, Expo dependency compatibility, and Metro bundles.

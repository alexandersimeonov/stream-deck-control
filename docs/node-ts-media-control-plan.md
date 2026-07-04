# Node/TypeScript Media Control App Plan

Last updated: 2026-07-04

## Goal

Build a Windows and macOS compatible media-control system for a 6-button Stream Deck that can control connected devices and kid-friendly local scenes: Spotify playback, Philips Hue lights, webcams, a local photo gallery, a space command mode, and a TV scene surface.

The preferred design is an official Elgato Stream Deck plugin backed by a local Node/TypeScript companion service. The plugin owns the Stream Deck button UX. The companion service owns integrations, auth, state, debouncing, local web pages, and the TV scene surface.

```text
Stream Deck hardware
  -> Elgato Stream Deck app
  -> custom official Stream Deck plugin
  -> local Node/TypeScript companion service
  -> Spotify Web API
  -> Philips Hue Bridge API
  -> local webcam devices
  -> local photo gallery
  -> local /tv scene surface for Samsung TV/browser/Tizen
```

## Non-Goals For V1

- No custom raw HID Stream Deck driver.
- No replacement for the Elgato Stream Deck desktop app.
- No complex Samsung TV app logic. The V1 Tizen app is only a thin wrapper that loads `/tv`.
- No direct Windows-to-AirPlay streaming requirement.
- No broad smart-home platform dependency such as Home Assistant unless needed later.

## Product Shape

V1 should ship as:

- A Stream Deck plugin installed into the official Elgato Stream Deck app.
- A local background companion service started automatically by the plugin or installer.
- A local web UI for setup, diagnostics, and per-mode pages.
- A local `/tv` scene surface that can be opened manually on a TV browser, tablet, laptop, HDMI-connected display, or minimal Tizen wrapper app.
- A minimal Samsung Tizen wrapper app installable by USB that opens the configured `/tv` URL.

The Stream Deck uses modes. Button 1 is reserved as the mode button. Pressing it cycles through modes, updates all button visuals, and loads the matching local web page.

Mode cycle:

```text
Music -> Hue -> Webcam -> Space -> Gallery -> Parent -> Music
```

Every mode owns:

- A Stream Deck button layout.
- Button icons, labels, and active/error states.
- A local web page served by the Node service.
- A small command set.
- A kid-safe policy for what can happen when buttons are pressed repeatedly.

Music mode:

```text
+-------------+-------------+-------------+
| Mode        | Play/Pause  | Next Track  |
+-------------+-------------+-------------+
| Kid Music   | Volume -    | Stop All    |
+-------------+-------------+-------------+
```

Hue mode:

```text
+-------------+-------------+-------------+
| Mode        | Lights      | Cozy Scene  |
+-------------+-------------+-------------+
| Bright -    | Bright +    | Stop All    |
+-------------+-------------+-------------+
```

Webcam mode:

```text
+-------------+-------------+-------------+
| Mode        | Camera 1    | Camera 2    |
+-------------+-------------+-------------+
| Snap        | Gallery     | Stop All    |
+-------------+-------------+-------------+
```

Space mode:

```text
+-------------+-------------+-------------+
| Mode        | Launch      | Engines     |
+-------------+-------------+-------------+
| Shields     | Hyperdrive  | Stop All    |
+-------------+-------------+-------------+
```

Gallery mode:

```text
+-------------+-------------+-------------+
| Mode        | Previous    | Next        |
+-------------+-------------+-------------+
| Slideshow   | Favorite    | Stop All    |
+-------------+-------------+-------------+
```

## Architecture

### 1. Stream Deck Plugin

Use the official Elgato Stream Deck plugin model.

Responsibilities:

- Define actions for buttons.
- Render button titles/icons/states.
- Receive button press, release, long-press, and page events.
- Read per-action settings from the Stream Deck property inspector.
- Send commands to the local companion service over `http://127.0.0.1:<port>` or WebSocket.
- Display degraded states when the companion service, Spotify, Hue, or webcams are unavailable.
- Treat button 1 as the global mode-cycle button.
- Re-render all six buttons when the active mode changes.

Candidate actions:

- `mode.next`
- `mode.set`
- `spotify.playPause`
- `spotify.next`
- `spotify.previous`
- `spotify.playPlaylist`
- `spotify.volumeUp`
- `spotify.volumeDown`
- `hue.toggleGroup`
- `hue.scene`
- `hue.brightnessUp`
- `hue.brightnessDown`
- `webcam.select`
- `webcam.refresh`
- `webcam.openPage`
- `webcam.snapshot`
- `gallery.open`
- `gallery.next`
- `gallery.previous`
- `gallery.slideshow`
- `scene.space.launch`
- `scene.space.engines`
- `scene.space.shields`
- `scene.space.hyperdrive`
- `global.stopAll`
- `global.lock`
- `global.openPage`

Avoid a vague `system.*` namespace. Use `global.*` only for app-level actions that apply across modes, such as stop-all, lock, and opening the current mode page.

The plugin should stay thin. Avoid putting Spotify OAuth, Hue bridge pairing, rate limiting, and persistence directly inside the plugin.

### 2. Companion Service

Use Node.js and TypeScript.

Responsibilities:

- Expose local API for plugin commands.
- Manage Spotify OAuth tokens and refresh.
- Manage Hue bridge discovery, app-key creation, and local API calls.
- Store app settings and integration tokens in a local config file for V1 simplicity.
- Enforce kid-safe rules.
- Track current playback/light state.
- Push state updates back to the plugin over WebSocket.
- Detect local webcams and expose them to the web UI.
- Store webcam snapshots in a local gallery folder.
- Serve all local mode web apps.
- Provide a local setup UI.
- Maintain the current mode and broadcast mode changes.

Suggested packages:

- Runtime: Node.js LTS.
- HTTP server: Fastify or Express.
- WebSocket: `ws` or the framework's native support.
- Config validation: Zod.
- Logging: Pino.
- Desktop packaging later: Electron, Tauri, or a plain Node service with installers.

### 3. Local Setup UI

Serve at:

```text
http://127.0.0.1:43170
```

Suggested pages:

- `/setup` - guided setup.
- `/setup/spotify` - connect Spotify.
- `/setup/hue` - pair Hue Bridge.
- `/setup/webcams` - detect and name cameras.
- `/buttons` - map buttons to actions.
- `/status` - show connected services.
- `/modes/music` - music mode GUI.
- `/modes/hue` - Hue mode GUI.
- `/modes/webcam` - webcam mode GUI.
- `/modes/gallery` - local photo gallery GUI.
- `/modes/space` - spaceship command mode GUI.
- `/tv` - TV-optimized scene surface.

All pages must be served by the local Node web server. No external hosted GUI is required for normal operation.

Each mode page includes a debug console docked at the bottom. The console must be toggle-able and should show recent events, command requests, device responses, warnings, and kid-safe policy blocks.

Mode pages should also be reachable by LAN IP:

```text
http://<laptop-lan-ip>:43170/modes/webcam
http://<laptop-lan-ip>:43170/modes/hue
http://<laptop-lan-ip>:43170/tv
```

That URL can be opened on the Samsung TV browser and bookmarked.

## Modes

Modes are the main product abstraction.

The active mode controls:

- The Stream Deck button map.
- Button visuals.
- The browser page shown locally.
- Which device commands are available.
- Which debug events are emphasized.

Global button contract:

- Button 1 short press: cycle to the next mode.
- Button 1 long press: return to safe default mode, usually Music or locked Home.
- Button 6: `Stop All` in every child-facing mode.

Mode change flow:

```text
button 1 pressed
  -> plugin sends POST /api/modes/next
  -> companion service updates active mode
  -> companion service broadcasts mode state
  -> plugin redraws all button icons/labels
  -> local GUI navigates to the mode page
```

The GUI can be open on the laptop, a tablet, Samsung TV browser, or Tizen wrapper app. If no browser or TV app is open, mode changes still update the Stream Deck and connected devices.

### Music Mode

Purpose:

- Kid-safe Spotify controls.
- Music state for the local page and `/tv` music visualization.

Buttons:

- Mode.
- Play/pause.
- Next track.
- Kid playlist.
- Volume down.
- Stop all.

Page:

- Current track.
- Artist.
- Album art.
- Playback state.
- Active Spotify device.
- Debug console.

TV scene:

- Shows current track, album art, and simple music visuals when Music mode is active.

### Hue Mode

Purpose:

- Simple room/scene lighting controls.

Buttons:

- Mode.
- Toggle default room.
- Cozy scene.
- Brightness down.
- Brightness up.
- Stop all.

Page:

- Current room/zone state.
- Scene buttons.
- Brightness state.
- Bridge connection state.
- Debug console.

TV scene:

- Shows room/scene name, brightness, and a color wash matching the active Hue state.

Detailed Hue controls can be designed later.

### Webcam Mode

Purpose:

- Show local webcams in a locally served web page.
- Switch active camera from Stream Deck buttons.
- Snap photos into a local gallery.
- Keep camera behavior simple and visible.

Buttons:

- Mode.
- Camera 1.
- Camera 2.
- Snap photo.
- Open gallery.
- Stop all.

Page:

- List of detected webcams.
- Large active webcam viewer.
- Camera names and availability.
- Snapshot flash/confirmation.
- Link to local gallery viewer.
- Last selected camera.
- Debug console.

TV scene:

- Shows a camera-active state and last snapshot confirmation.
- Does not show live camera video by default unless explicitly enabled in Parent mode.

Implementation notes:

- Browser page should use `navigator.mediaDevices.enumerateDevices()` and `getUserMedia()` for video access.
- The first browser visit will require camera permission from the OS/browser.
- The Node service stores friendly camera names and the selected camera device ID when available.
- The page, not the Node service, should own the live video stream for V1. This avoids native camera capture dependencies on Windows and macOS.
- Stream Deck camera buttons send the selected camera ID to the companion service, which broadcasts it to the webcam page over WebSocket.
- If the webcam page is not open, camera selection is stored but no camera stream starts.
- Snapshot capture happens in the browser from the active video frame, then uploads the image blob to the local Node service.
- The Node service writes snapshots to the local gallery folder and records metadata in a small local index.
- Snapshots should use timestamped filenames and avoid cloud sync by default.

Kid-safe rules:

- No recording in V1.
- Snapshots are allowed in V1, but only saved locally.
- No remote internet streaming.
- No automatic sharing.
- Show a clear on-page indicator when a camera is active.
- `Stop All` stops camera preview on all connected pages.

### Gallery Mode

Purpose:

- View photos snapped from Webcam mode.
- Keep all photos local to the laptop unless a parent manually exports them.

Buttons:

- Mode.
- Previous photo.
- Next photo.
- Slideshow.
- Favorite.
- Stop all.

Page:

- Large photo viewer.
- Thumbnail strip.
- Date/time photo was taken.
- Camera source if known.
- Favorite marker.
- Debug console.

TV scene:

- Shows the selected gallery photo or slideshow.

Implementation notes:

- Store image files under the app data directory.
- Store metadata in a JSON or SQLite index.
- Do not delete photos from kid-facing controls in V1.
- Parent mode can later add delete/export tools.

### Space Command Mode

Purpose:

- A playful local scene where the Stream Deck becomes a spaceship control panel.
- It is not tied to real-world risk; buttons trigger local visuals, sounds, optional Hue effects, and optional Spotify playlists.

Buttons:

- Mode.
- Launch.
- Engines.
- Shields.
- Hyperdrive.
- Stop all.

Page:

- Fullscreen spaceship dashboard.
- Launch countdown.
- Engine status.
- Shield status.
- Starfield or space scene.
- Debug console.

TV scene:

- Shows the spaceship command scene full-screen.
- Reacts to launch, engines, shields, and hyperdrive events over WebSocket.

Device behaviors:

- Launch can start a countdown, play a local sound, set Hue lights to a launch scene, and optionally start a space playlist.
- Engines can toggle animated engine visuals and a Hue color pulse.
- Shields can toggle a blue/green light scene.
- Hyperdrive can trigger a short visual burst, faster music, and bright/animated Hue scene.
- Stop all returns music/lights/visuals to the configured safe state.

Kid-safe rules:

- No destructive actions.
- No external calls except configured Spotify/Hue actions.
- No infinite loud sounds.
- Cool down repeated launch/hyperdrive presses.

### Parent Mode

Purpose:

- Settings and actions that should not be easy for a child to trigger.

Buttons:

- Mode.
- Volume up.
- Pair Hue.
- Open setup.
- Lock panel.
- Stop all.

Entry should require long press or a simple parent gesture, such as holding the mode button.

## Integrations

### Elgato Stream Deck

Use the official Stream Deck plugin SDK and package format.

Implementation plan:

1. Create plugin manifest and action definitions.
2. Add a property inspector for configurable actions.
3. Implement button event handlers.
4. Connect plugin to the companion service over localhost.
5. Add reconnection and visible error state.
6. Package for Windows and macOS Stream Deck app installs.

References:

- Elgato Stream Deck SDK docs: https://docs.elgato.com/sdk
- Elgato Marketplace / plugin ecosystem: https://marketplace.elgato.com/stream-deck/plugins

### Philips Hue

Use the official Philips Hue Bridge local API.

Implementation plan:

1. Discover bridges with mDNS or Hue discovery endpoint.
2. Ask the user to press the Hue Bridge link button.
3. Create and store a Hue app key.
4. Read rooms, zones, lights, and scenes.
5. Control lights/scenes through grouped-light and scene endpoints.
6. Cache bridge IP/app key and provide reconnect flow.

V1 actions:

- Toggle a room or zone.
- Activate a named scene.
- Set brightness.
- Stop-all fallback scene, such as warm low brightness.

References:

- Philips Hue Developer Program: https://developers.meethue.com/
- Philips Hue API v2: https://developers.meethue.com/develop/hue-api-v2/

### Webcams

Use browser-native WebRTC camera APIs for V1 instead of native camera capture packages.

Implementation plan:

1. Serve `/modes/webcam` from the local Node service.
2. Use `navigator.mediaDevices.enumerateDevices()` to list video inputs.
3. Request camera permission from the browser.
4. Show the active camera in a large preview.
5. Store friendly names and preferred order in the companion config.
6. Let Stream Deck buttons select cameras by configured slot.
7. Broadcast camera changes to every open webcam page over WebSocket.

V1 actions:

- Select camera 1/2/3.
- Cycle camera.
- Refresh camera list.
- Stop camera preview.
- Snap photo to local gallery.

References:

- MDN MediaDevices API: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices
- MDN getUserMedia: https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia

### Local Gallery

Use the companion service as the only writer for snapshots.

Implementation plan:

1. Receive snapshot uploads from the webcam page.
2. Validate content type and size.
3. Store image files in a dedicated user-visible gallery folder.
4. Write metadata to a local index.
5. Serve gallery thumbnails and full images from authenticated/local-only routes.
6. Provide gallery navigation through Stream Deck buttons and the `/modes/gallery` page.

Default storage:

Windows:

```text
%USERPROFILE%\Pictures\StreamDeckControl
```

macOS:

```text
~/Pictures/StreamDeckControl
```

Fallback if Pictures is unavailable:

```text
~/Documents/StreamDeckControl
```

V1 actions:

- Save snapshot.
- Previous photo.
- Next photo.
- Start/stop slideshow.
- Mark favorite.

### Local Scenes

Scenes are app-owned experiences that can coordinate local GUI, Hue, Spotify, and Stream Deck visuals.

The first scene should be `space`.

Implementation plan:

1. Define scene actions in the mode registry.
2. Serve `/modes/space` from the local Node service.
3. Use WebSocket events to update the page when Stream Deck buttons are pressed.
4. Optionally call Hue/Spotify adapters from scene actions.
5. Keep all scene assets local.

V1 actions:

- Launch.
- Toggle engines.
- Toggle shields.
- Hyperdrive.
- Stop scene.

### TV Scene Surface

The TV surface is a single local page at `/tv` that follows the active mode and scene state.

Purpose:

- Provide one stable URL for Samsung TV browser and the Tizen wrapper.
- Avoid needing the TV to know about individual mode URLs.
- Let the Stream Deck and companion service push mode/scene changes to the TV over WebSocket.

Behavior:

- On load, `/tv` connects to the companion WebSocket.
- It requests the current active mode and scene state.
- It renders the TV view for the current mode.
- It updates when `modeChanged`, `sceneChanged`, `galleryChanged`, `spotifyState`, `hueState`, or `debug` events arrive.
- It should show a simple reconnecting/offline state if the companion service is unavailable.

Default URL:

```text
http://<laptop-lan-ip>:43170/tv
```

WebSocket:

```text
ws://<laptop-lan-ip>:43170/ws
```

V1 TV scenes:

- Music: track, artist, album art, simple visualizer.
- Hue: current scene and color wash.
- Webcam: active camera name and latest snapshot confirmation, no live video by default.
- Gallery: selected photo or slideshow.
- Space: fullscreen spaceship command scene.

### Samsung Tizen Wrapper

The Tizen app should be intentionally thin.

Purpose:

- Launch a fixed companion-service URL on the TV.
- Keep the TV in a full-screen web surface.
- Let the companion service drive everything through `/tv` and WebSocket events.

Configuration:

- Predefined companion IP and port for early builds, for example `http://192.168.1.50:43170/tv`.
- Store this URL in a small config file or build-time constant.
- IP changes can be handled by rebuilding the Tizen package or editing the USB package config in V1.

Implementation plan:

1. Build a minimal Tizen web app.
2. On app start, load the configured `/tv` URL in full-screen mode.
3. If the URL cannot load, show a local fallback screen with the configured IP and troubleshooting text.
4. Keep all scene rendering in the hosted `/tv` page, not in Tizen-specific code.
5. Optionally add a reconnect timer.

The Tizen app should not directly call Spotify, Hue, webcams, or gallery APIs. It should only display the hosted `/tv` page.

USB install plan:

1. Build the Tizen web app package.
2. Put the package on a USB drive using the folder/layout expected by the target Samsung TV model.
3. Enable developer or USB app install mode on the TV if required by that model/firmware.
4. Install or launch the app from USB.
5. Confirm the TV can reach `http://<laptop-lan-ip>:43170/tv`.
6. Leave the app pinned or easily reachable in the TV app list.

The repo should include a dedicated install guide:

```text
docs/tizen-usb-install.md
```

That guide should cover:

- How to set the companion IP.
- How to build the Tizen wrapper.
- USB folder layout.
- TV-side install steps.
- Troubleshooting for unreachable laptop IP, firewall, and changed Wi-Fi network.

### Spotify

Use Spotify Web API for playback control.

Requirements:

- Spotify Premium is required for Web API playback control.
- User must create or authorize a Spotify developer app.
- Use Authorization Code with PKCE for a desktop/local app flow.

Scopes likely needed:

- `user-read-playback-state`
- `user-modify-playback-state`
- `user-read-currently-playing`
- `playlist-read-private`

V1 actions:

- Play/pause.
- Next track.
- Start configured playlist.
- Set volume.
- Transfer playback to a selected active device when needed.

References:

- Spotify Web API: https://developer.spotify.com/documentation/web-api
- Spotify authorization: https://developer.spotify.com/documentation/web-api/concepts/authorization
- Spotify player endpoints: https://developer.spotify.com/documentation/web-api/reference/#/operations/get-information-about-the-users-current-playback

## Kid-Safe Controls

Safety behavior should live in the companion service, not only the plugin.

Rules:

- Debounce repeated button presses.
- Rate-limit API calls per action.
- Cap max volume, default `45`.
- Make `Stop All` always available.
- Keep button 1 reserved for mode switching.
- Require long-press or parent mode for volume above cap, admin pages, pairing, and config changes.
- Support quiet hours.
- Support a lock mode where only `Mode`, `Stop All`, `Lights`, and `Kid Music` work.
- Do not record or upload webcam video in V1.
- Save webcam snapshots only to the local gallery.
- Do not provide kid-facing delete/export/share actions for gallery photos.
- Make active camera state visually obvious on the webcam page.

Example policy:

```json
{
  "safety": {
    "maxVolume": 45,
    "buttonCooldownMs": 750,
    "dangerousActionLongPressMs": 1800,
    "quietHours": {
      "enabled": true,
      "start": "20:00",
      "end": "07:00"
    }
  }
}
```

## Persistence And Configuration

Use simple local persistence for V1.

Persistence layers:

- Browser `localStorage` for per-browser UI preferences only.
- Companion config JSON for app settings, device settings, and integration tokens.
- Dedicated Pictures gallery folder for webcam snapshots.
- JSON or SQLite gallery index for photo metadata.

This deliberately avoids OS keychain integration in V1. The tradeoff is that Spotify refresh tokens and Hue app keys are easier to inspect on disk. That is acceptable for the first local-only build if the config file is stored in the user's profile and not synced or committed.

Config examples:

Windows:

```text
%APPDATA%\media-control\config.json
```

macOS:

```text
~/Library/Application Support/media-control/config.json
```

Secrets:

- Spotify refresh token in local config.
- Hue app key in local config.
- Do not commit config files.
- Do not expose tokens in logs, debug console, Stream Deck state, or `/tv`.

Example config:

```json
{
  "server": {
    "port": 43170
  },
  "spotify": {
    "defaultDeviceName": "Living Room",
    "kidPlaylistUri": "spotify:playlist:...",
    "refreshToken": "stored-locally-for-v1"
  },
  "hue": {
    "bridgeId": "...",
    "appKey": "stored-locally-for-v1",
    "defaultRoom": "Living Room",
    "scenes": {
      "cozy": "...",
      "stopAll": "..."
    }
  },
  "webcams": {
    "preferredOrder": ["camera-id-1", "camera-id-2"],
    "names": {
      "camera-id-1": "Laptop Camera",
      "camera-id-2": "Playroom Camera"
    }
  },
  "gallery": {
    "folder": "~/Pictures/StreamDeckControl",
    "maxSnapshotBytes": 5000000,
    "allowKidSnapshots": true
  },
  "tv": {
    "enabled": true,
    "publicBaseUrl": "http://192.168.1.50:43170",
    "showLiveWebcam": false
  },
  "scenes": {
    "space": {
      "spotifyPlaylistUri": "spotify:playlist:...",
      "hueLaunchScene": "...",
      "hueShieldsScene": "..."
    }
  },
  "streamDeck": {
    "profile": "default-6-button",
    "defaultMode": "music",
    "modeCycle": ["music", "hue", "webcam", "space", "gallery", "parent"]
  }
}
```

## Local API Contract

The plugin should communicate with the companion service through a small stable API.

HTTP examples:

```http
GET /api/status
GET /api/modes
GET /api/modes/current
POST /api/modes/next
POST /api/modes/:modeId
GET /api/tv/state
POST /api/actions/spotify.playPause
POST /api/actions/spotify.next
POST /api/actions/spotify.playPlaylist
POST /api/actions/hue.toggleGroup
POST /api/actions/hue.scene
POST /api/actions/webcam.select
POST /api/actions/webcam.refresh
POST /api/actions/webcam.snapshot
POST /api/actions/gallery.next
POST /api/actions/gallery.previous
POST /api/actions/gallery.slideshow
POST /api/actions/scene.space.launch
POST /api/actions/scene.space.engines
POST /api/actions/scene.space.shields
POST /api/actions/scene.space.hyperdrive
POST /api/actions/global.stopAll
POST /api/gallery/snapshots
GET /api/gallery/photos
GET /api/gallery/photos/:photoId
GET /api/debug/events
```

WebSocket examples:

```json
{
  "type": "state",
  "spotify": {
    "isPlaying": true,
    "track": "Song",
    "artist": "Artist",
    "volume": 35
  },
  "hue": {
    "livingRoomOn": true,
    "brightness": 60
  }
}
```

```json
{
  "type": "modeChanged",
  "mode": "webcam",
  "page": "/modes/webcam",
  "buttons": [
    { "slot": 0, "label": "Mode", "icon": "mode-webcam" },
    { "slot": 1, "label": "Cam 1", "icon": "camera" },
    { "slot": 2, "label": "Cam 2", "icon": "camera" },
    { "slot": 3, "label": "Cam 3", "icon": "camera" },
    { "slot": 4, "label": "Refresh", "icon": "refresh" },
    { "slot": 5, "label": "Stop", "icon": "stop" }
  ]
}
```

```json
{
  "type": "buttonState",
  "slot": 0,
  "label": "Pause",
  "status": "active"
}
```

```json
{
  "type": "debug",
  "level": "info",
  "scope": "webcam",
  "message": "Saved snapshot: 2026-07-04T12-00-00.000Z.jpg",
  "timestamp": "2026-07-04T12:00:00.000Z"
}
```

```json
{
  "type": "tvState",
  "mode": "space",
  "scene": {
    "id": "space",
    "phase": "launch-countdown",
    "countdown": 5,
    "engines": true,
    "shields": false
  }
}
```

## Debug Console

Every locally served GUI page must include a shared bottom debug console component.

Behavior:

- Hidden by default on kid-facing screens.
- Toggle-able with a small button, keyboard shortcut, or parent-mode button.
- Shows recent events from the companion service.
- Filters by mode and device.
- Uses simple severity levels: `debug`, `info`, `warn`, `error`.
- Never exposes secrets, OAuth tokens, Hue app keys, or full local credential paths.

Useful events:

- Mode entered.
- Button pressed.
- Action accepted.
- Action blocked by kid-safe policy.
- Spotify request/response summary.
- Hue request/response summary.
- Webcam permission/device state.
- Snapshot save result.
- Gallery navigation.
- Scene action state.
- TV client connect/disconnect.
- WebSocket connect/disconnect.

## TV Scene Surface

The only TV/display route is `/tv`. Music visualization is a scene inside `/tv`, not a separate page.

V1:

- TV-optimized responsive web page at `/tv`.
- Fullscreen responsive web page.
- WebSocket connection to companion service.
- Follows active mode and scene state.
- Shows current track, artist, album art, play state, and simple animated background in Music mode.
- Shows Space, Gallery, Hue, and Webcam-specific TV scenes.

Samsung TV flow:

1. Start companion service on the laptop.
2. Find laptop LAN IP in setup UI.
3. Open `http://<laptop-lan-ip>:43170/tv` in Samsung TV browser.
4. Bookmark it.
5. Stream Deck mode changes and scene buttons update the page live.

Do not depend on automated Samsung browser launching in V1. Use the USB-installed Tizen wrapper as the preferred TV launch path once `/tv` is reachable on the LAN.

## Cross-Platform Support

### Windows

Support:

- Windows 10/11.
- Elgato Stream Deck desktop app.
- Spotify desktop app or other active Spotify Connect device.
- Hue Bridge on same LAN.

Installer considerations:

- Install companion service.
- Install Stream Deck plugin package.
- Add optional startup entry.
- Open local setup page after install.

### macOS

Support:

- Current macOS versions supported by Stream Deck.
- Elgato Stream Deck desktop app.
- Spotify desktop app or other active Spotify Connect device.
- Hue Bridge on same LAN.

Installer considerations:

- App bundle or signed package later.
- LaunchAgent for background service if needed.
- Store V1 tokens in the local companion config file.
- Avoid requiring admin privileges for V1 where possible.

## Repository Structure

Suggested monorepo:

```text
media-control/
  apps/
    companion/
      src/
        integrations/
          spotify/
          hue/
          webcam/
          gallery/
        modes/
        scenes/
        safety/
        server/
        web/
          pages/
          debug-console/
      package.json
    streamdeck-plugin/
      src/
      property-inspector/
      manifest.json
      package.json
    tizen-tv/
      config.xml
      index.html
      src/
      package.json
  packages/
    shared/
      src/
        actions.ts
        config.ts
        events.ts
        modes.ts
  docs/
    node-ts-media-control-plan.md
  package.json
  pnpm-workspace.yaml
  tsconfig.base.json
```

Use `pnpm` workspaces unless there is a reason to prefer npm.

## Milestones

### Milestone 0 - Research Spike

- Confirm target Stream Deck model and Stream Deck app version.
- Confirm Hue Bridge generation and firmware.
- Confirm Spotify account type and playback devices.
- Confirm browser camera permission behavior on Windows and macOS.
- Confirm local snapshot capture and gallery write path.
- Confirm Samsung TV browser can reach laptop-hosted `/tv`.

Exit criteria:

- A Stream Deck plugin can call a local endpoint.
- A laptop-hosted mode page loads from another device on LAN.
- `/tv` receives mode changes over WebSocket.
- Webcam mode can preview one local camera in the browser.
- Webcam mode can save one local snapshot.

### Milestone 1 - Companion Service Skeleton

- Create TypeScript service.
- Add local HTTP and WebSocket server.
- Add config loading and validation.
- Add status endpoint.
- Add mode registry.
- Add basic mode routes.
- Add `/tv` route.
- Add shared debug event stream.

Exit criteria:

- `GET /api/status` works.
- `/modes/music`, `/modes/hue`, `/modes/webcam`, `/modes/gallery`, and `/modes/space` work locally.
- `/tv` follows active mode state.
- Debug console receives service events.

### Milestone 2 - Stream Deck Plugin Skeleton

- Create official Elgato plugin package.
- Add 6 starter actions.
- Add basic icons/titles.
- Reserve button 1 for mode cycling.
- On key press, call companion service.
- Display offline state if service is unavailable.

Exit criteria:

- Pressing each Stream Deck button reaches the companion service.
- Cycling modes redraws all six Stream Deck buttons.

### Milestone 3 - Webcam Mode

- Add `/modes/webcam`.
- List browser-visible cameras.
- Add active camera preview.
- Add WebSocket camera selection.
- Add local snapshot upload.
- Add basic gallery write path.
- Add Stream Deck camera buttons.
- Add debug events for permission/device changes.

Exit criteria:

- Stream Deck can switch active camera on the local webcam page.
- Stream Deck can snap a local photo.
- Stop-all stops the webcam preview.

### Milestone 4 - Gallery Mode

- Add `/modes/gallery`.
- Add photo index.
- Add thumbnail and full-photo routes.
- Add previous/next/slideshow controls.
- Add favorite marker.

Exit criteria:

- Photos snapped in Webcam mode appear in Gallery mode.
- Stream Deck can navigate gallery photos.

### Milestone 5 - Space Command Mode

- Add `/modes/space`.
- Add launch, engines, shields, and hyperdrive actions.
- Add local visual and sound hooks.
- Add optional Hue scene hooks.
- Add optional Spotify playlist hook.
- Add cooldowns for repeated scene actions.

Exit criteria:

- Entering Space mode redraws the Stream Deck and opens the spaceship dashboard.
- Buttons trigger visible local scene changes.

### Milestone 6 - Hue Integration

- Add bridge discovery.
- Add link-button pairing.
- Store app key securely.
- List rooms/scenes.
- Implement toggle room and activate scene.

Exit criteria:

- Stream Deck can toggle a selected Hue room and activate a scene.

### Milestone 7 - Spotify Integration

- Add OAuth PKCE flow.
- Store refresh token securely.
- List playback devices.
- Implement play/pause, next, playlist start, volume cap.

Exit criteria:

- Stream Deck can control Spotify playback within safety limits.

### Milestone 8 - Kid-Safe Mode

- Add debouncing and rate limits.
- Add volume cap.
- Add lock mode.
- Add long-press handling for parent actions.
- Add stop-all action.
- Add per-mode button cooldowns.
- Add parent-only mode entry.

Exit criteria:

- Button mashing does not create unstable behavior.
- Stop-all reliably pauses music and sets a calm light scene.
- Stop-all stops webcam previews.
- Stop-all stops active local scenes.

### Milestone 9 - TV Scene Surface

- Add `/tv` mode-aware scene surface.
- Add current track display.
- Add album art and animated background.
- Add connection status.
- Add fullscreen-friendly TV layout.

Exit criteria:

- Samsung TV browser can show `/tv` and receive live mode/scene updates.

### Milestone 10 - Tizen Wrapper And USB Install

- Add minimal Tizen web app.
- Configure fixed companion IP and `/tv` URL.
- Add offline fallback screen.
- Add USB package/build output.
- Add `docs/tizen-usb-install.md`.
- Verify full-screen display on Samsung TV.

Exit criteria:

- Launching the Tizen app opens the hosted `/tv` scene surface.
- Mode and scene changes reach the TV through the hosted page WebSocket.
- The app can be installed or launched from USB on the target Samsung TV.

### Milestone 11 - Packaging

- Package Stream Deck plugin.
- Package companion service for Windows and macOS.
- Package Tizen wrapper for USB install.
- Add first-run setup flow.
- Add troubleshooting docs.

Exit criteria:

- Fresh Windows and macOS installs can complete setup without dev tooling.

## Testing Strategy

Unit tests:

- Config validation.
- Safety/rate-limit policies.
- Action routing.
- Spotify/Hue API adapters with mocked HTTP.

Integration tests:

- Companion API commands.
- WebSocket state updates.
- Mode switching.
- TV state updates.
- Debug event stream.
- Snapshot upload and gallery indexing.
- Token refresh behavior.

Manual hardware tests:

- Stream Deck button press/release/long-press.
- Hue pairing and scene activation.
- Spotify device selection and playback control.
- Webcam permission, camera listing, and camera switching.
- Webcam snapshots and gallery navigation.
- Space mode scene controls.
- `/tv` on Samsung TV browser.
- Tizen wrapper loading hosted `/tv`.

Failure-mode tests:

- Spotify token expired.
- Hue bridge offline.
- Companion service offline.
- Network changes laptop IP.
- Repeated button presses by a child.
- Browser denies webcam permission.
- Webcam is unplugged while active.
- Snapshot write fails due to disk permissions or disk space.
- Gallery contains corrupt image metadata.

## Open Questions

- Exact Stream Deck model: Mini 6-button, Neo, or another 6-button-compatible layout?
- Is the Stream Deck always connected to the Windows laptop, or should macOS be a first-class daily-use target too?
- Should Spotify playback be forced to the laptop, or any Spotify Connect device?
- Which Hue rooms/zones/scenes should be exposed?
- Which webcams should appear in the kid-facing rotation?
- How many snapshots should be retained before requiring parent cleanup?
- Should Space mode trigger only local visuals, or also Hue/Spotify by default?
- Should `/tv` show live webcam video at all, or only camera/snapshot state?
- Should the Tizen wrapper use fixed IP only, or add pairing/discovery after V1?
- Is installer polish required, or is a developer-run service acceptable for the first working version?

## Recommended V1 Scope

Build this first:

- Official Elgato Stream Deck plugin.
- Node/TypeScript companion service.
- Mode system with button 1 cycling modes.
- Local Node-served GUI page per mode.
- Shared toggle-able debug console on every page.
- Webcam mode with browser-based camera preview, Stream Deck camera switching, and local snapshots.
- Gallery mode for viewing local snapshots.
- Space command mode with launch, engines, shields, and hyperdrive controls.
- `/tv` scene surface updated over WebSocket.
- Spotify play/pause, next, kid playlist, and capped volume.
- Hue room toggle and one cozy scene.
- Stop-all button.
- TV scene surface at `/tv`.
- Minimal Tizen wrapper installed by USB and loading `/tv`.
- Manual Samsung TV browser bookmark for `/tv` as fallback.

Defer:

- Polished Samsung TV app.
- Automatic TV browser launch.
- AirPlay streaming.
- Marketplace-quality plugin publishing.
- Complex multi-profile editor.

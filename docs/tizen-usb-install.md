# Samsung Tizen USB Install Plan

Last updated: 2026-07-04

## Goal

Install a minimal Samsung Tizen wrapper app by USB. The app does not implement media control itself. It opens the locally hosted TV surface:

```text
http://<laptop-lan-ip>:43170/tv
```

The Node/TypeScript companion service remains the source of truth. The TV app is only a full-screen display client.

## App Behavior

On launch:

1. Load the configured `/tv` URL.
2. Let the hosted page connect to the companion WebSocket.
3. Show mode and scene updates pushed by the companion service.
4. If the page cannot load, show a local fallback screen with the configured IP and basic troubleshooting.

The Tizen app should not call Spotify, Hue, webcam, or gallery APIs directly.

## Configuration

For V1, use a fixed companion URL.

Example:

```text
http://192.168.1.50:43170/tv
```

Store it as a build-time value or small config file inside the Tizen app package.

If the laptop IP changes, rebuild or edit the package config and reinstall from USB.

## Build Output

The Tizen build should produce a USB-installable package/folder for the target Samsung TV.

Expected repo location:

```text
apps/tizen-tv/
```

Expected output location:

```text
dist/tizen-tv-usb/
```

Exact USB folder layout can vary by TV model and firmware, so the implementation should document the verified layout once tested on the target TV.

## USB Install Steps

1. Start the companion service on the laptop.
2. Confirm the TV and laptop are on the same network.
3. From another device, verify:

```text
http://<laptop-lan-ip>:43170/tv
```

4. Build the Tizen wrapper with the correct companion URL.
5. Copy the Tizen build output to a USB drive.
6. Plug the USB drive into the Samsung TV.
7. Enable developer or USB app install mode if the TV model requires it.
8. Install or launch the wrapper app from USB.
9. Confirm the app opens `/tv`.
10. Press Stream Deck mode buttons and verify the TV updates.

## Troubleshooting

If the TV cannot load `/tv`:

- Confirm the laptop IP is correct.
- Confirm the companion service is running.
- Confirm Windows/macOS firewall allows local network access to the companion port.
- Confirm the TV and laptop are on the same Wi-Fi/LAN.
- Try opening `/tv` in the Samsung TV browser manually.
- Rebuild the Tizen package if the laptop IP changed.

If WebSocket updates do not arrive:

- Confirm `/tv` loads from the companion service, not a cached local fallback page.
- Confirm `ws://<laptop-lan-ip>:43170/ws` is reachable from the TV page.
- Check the `/tv` fallback/debug screen.
- Check the companion debug console for TV client connect/disconnect events.

## V1 Constraints

- Fixed IP is acceptable.
- USB install is acceptable.
- No TV-side Spotify/Hue/webcam logic.
- No polished TV settings UI.
- No automatic discovery required.

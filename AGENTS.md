# AGENTS.md

## Project Overview

Single-file HTML enterprise attendance system. The entire application lives in `public/index.html` — no build tools, no bundler. React, Tailwind, Recharts, Lucide, and jsQR are all loaded via CDN. JSX is compiled in-browser by Babel Standalone.

## Key Architecture Decisions

### Single-File HTML
The app is intentionally one file. Do not split it into components or introduce a build system. All React components, styles (Tailwind utility classes), and CDN scripts co-exist in `public/index.html`.

### React via UMD
React 18 is loaded as a UMD script. There is a compatibility shim at the top of the script section:
```js
window.react = window.React;
window['react-dom'] = window.ReactDOM;
```
This enables libraries like Recharts that expect these globals.

### Lucide Icon Imports
Icons use a defensive fallback pattern — if the UMD bundle doesn't export a named icon, a text fallback is used. Always follow this pattern when adding new icons.

## Directory Structure

```
public/
  index.html          # The entire application
README.md             # Project readme
AGENTS.md             # This file
netlify.toml          # Netlify build config (publish = "public")
src/                  # TanStack Start scaffold (unused by main app)
```

## Key Components (inside public/index.html)

| Component | Purpose |
|---|---|
| `AttendanceScreen` | GPS check-in/out + QR scanner + selfie mode |
| `LeaveFormScreen` | Izin/Sakit/Cuti submission with document photo |
| `DashboardScreen` | Overview cards + charts |
| `TabKaryawan` | Employee CRUD management |
| `TabAbsensi` | Attendance record table |
| `TabGaji` | Payroll/slip gaji generation |
| `TabPengaturan` | Shift, meal allowance, overtime settings |
| `TabCuti` | Leave policy + shared leave schedule |
| `TabAkses` | Access matrix + default passwords |

## GPS Implementation

The `AttendanceScreen` GPS flow:
1. `watchPosition` with `highAccuracy: true`, timeout 15s
2. On success: reverse geocode via Nominatim, set `gpsStatus = 'active'`
3. On error: discriminate by `err.code` (1=denied, 2=unavailable, 3=timeout)
4. Auto-retry up to 3x for codes 2 and 3 (with 2-3s delay)
5. `watchIdRef` ref stores the watch ID for proper cleanup

GPS status reflected in MapPin icon color: cyan=active, amber=loading/retry, rose=error.

## QR Scanner Implementation

The QR scan loop runs every 150ms when `method === 'barcode'` and within radius:
1. Primary: `BarcodeDetector` API (Chrome/Edge)
2. Fallback: `jsQR` library (all modern browsers)
3. Debounce: 300ms between scan attempts
4. On success: stop camera stream, call `handleAction()`

jsQR is loaded via CDN: `https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.min.js`

## Coding Conventions

- All text labels are in Indonesian (Bahasa Indonesia)
- Tailwind utility classes only — no custom CSS except in `<style>` block
- State is local to each screen component via `useState`
- No global state management — props are passed down manually
- `GlassCard`, `Button`, `InputGroup`, `ActionButtons` are reusable UI primitives defined inline

## What NOT to Change

- UI layout, colors, spacing, animations — the design is intentionally fixed
- Tailwind class strings — changing them changes the UI
- Function/state names unless there is a strong reason
- The single-file structure
- CDN library versions (unless upgrading intentionally)

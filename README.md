# Sistem Absensi Enterprise

An enterprise attendance (absensi) system built as a single-file HTML application. Features a full-featured attendance management UI including GPS-based check-in, QR code scanning, leave management, payroll, and admin dashboards.

## Key Technologies

| Layer | Technology |
|---|---|
| UI Framework | React 18 (UMD/CDN) |
| JSX Compilation | Babel Standalone |
| Styling | Tailwind CSS (CDN) |
| Charts | Recharts (UMD/CDN) |
| Icons | Lucide React (UMD/CDN) |
| QR Scanning | jsQR + BarcodeDetector API |
| Backend | Google Apps Script (GAS) |
| Deployment | Netlify (static) |

## Features

- **GPS Attendance** — Location-based check-in/out with radius validation, retry mechanism, and reverse geocoding via Nominatim
- **QR Scanner** — Camera-based QR code scanning using BarcodeDetector API with jsQR fallback
- **Selfie Mode** — Photo-stamped attendance for out-of-office employees
- **Leave Management** — Izin, Sakit, Cuti with document photo capture
- **Payroll** — Slip gaji with overtime, deductions, and meal allowance calculations
- **Admin Dashboard** — Employee management, attendance reports, access matrix, shift settings
- **Dark/Light Mode** — Full theme toggle

## How to Run Locally

No build tools required. The entire application is a single HTML file.

```bash
# Option 1: Open directly in browser
open public/index.html

# Option 2: Serve via Netlify CLI (recommended for full feature support)
netlify dev
```

The app will be available at `http://localhost:8888`.

## Configuration

Edit these constants near the top of `public/index.html`:

```js
const GAS_URL = "...";              // Google Apps Script endpoint
const OFFICE_COORD = { lat, lng };  // Office GPS coordinates
const RADIUS_TOLERANCE_METERS = 100; // Allowed check-in radius
```

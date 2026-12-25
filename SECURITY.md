# Neymar Portfolio — security baseline

- The project is a static portfolio frontend served by a small Express process; it has no account or payment backend in the inspected code.
- Baseline response headers are set by the Express server: nosniff, frame denial, Referrer-Policy and restricted browser capabilities.
- The map key and OAuth portal values use Vite client environment variables. Values with the VITE_ prefix are embedded in the browser bundle and must be treated as public browser configuration, never as server secrets.
- Restrict the map/browser key by allowed referrers and API scope in its provider console. Do not store a service account or private API key under VITE_.
- No private .env values should be committed. The example file contains placeholders only.
- Run pnpm check and pnpm build before release. The CI workflow records this evidence when GitHub runners execute successfully.

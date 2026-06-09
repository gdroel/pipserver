# pipserver

Local + hosted listener for **App Store Server Notifications V2**. Decodes Apple's
signed (JWS) notification payloads and logs subscription lifecycle events —
purchases, cancellations, renewals, expirations, refunds, billing issues.

## Run locally

```bash
python3 server.py          # listens on :8080, POST /notifications
PORT=9000 python3 server.py
```

Expose to Apple during development with ngrok, then paste the URL into
App Store Connect → your app → App Information → App Store Server Notifications:

```bash
ngrok http 8080
# Sandbox URL: https://<subdomain>.ngrok-free.app/notifications
```

## Deploy (Render)

`render.yaml` defines a web service. On Render the public URL is the webhook URL:

```
https://<service>.onrender.com/notifications
```

## Note

This decodes Apple's JWS but does **not** verify the x5c signature chain. Fine for
logging/observability; verify the chain (e.g. Apple's `app-store-server-library`)
before using these events to grant entitlements on a public endpoint.

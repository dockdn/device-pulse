# pulse. — Device Pulse

Proactive warehouse device health monitoring. Know before it becomes a problem.

## Demo
Open index.html in a browser or visit https://device-pulse.vercel.app. No dependencies or credentials. All 24 devices are fictional. Simulate Wi-Fi disruption, application slowdown, device loss and recovery. History and settings are session-only.

## Architecture (planned)
Android agent or existing MDM telemetry → authenticated HTTPS ingestion → approved database → incident rules → IT dashboard. No live integrations exist yet.

## Without MDM
IT can manually install a signed APK on 3–5 approved pilot devices. Android background restrictions may require a foreground service and visible notification. Test battery impact, sleep behavior, permissions and offline buffering. Updates and enrollment require manual management unless an approved deployment system exists.

## Security
No employee activity, credentials, shipment data or real device telemetry in this public demo. Production requires IT-approved hosting, per-device authentication, access controls and retention. Never commit secrets.

## Roadmap
1. Demo and discovery.
2. Approved telemetry source and pilot.
3. Persistent history and incident deduplication.
4. Approved notification integration and rollout.

See docs/IT-DISCOVERY.md for meeting questions.
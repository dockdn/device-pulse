# pulse. — Device Pulse

**Know before it becomes a problem.**

A proactive warehouse device health monitoring proof of concept. This guide is written for both operational and technical readers.

## Current demo
Visit https://device-pulse.vercel.app or open `index.html` locally. No dependencies or credentials. All 24 devices are fictional. Buttons simulate Wi-Fi disruption, Logiwa slowdown, device loss and recovery. History/settings reset on refresh. The current demo is browser-only, uses illustrative thresholds and does not collect live telemetry, send tickets or install software. Production features below are proposals, not implemented.

## How it would work
Device or existing telemetry service → approved HTTPS collector → approved database → incident detection → IT dashboard. A heartbeat is a check-in, not a guarantee that every device function works.

## Technical discovery and decision guide
### 1. Device inventory
- **What it is:** Models, Android versions, asset IDs and fleet size.
- **Why:** Determines compatible APIs, permissions and deployment effort.
- **Ask IT:** Which models and Android versions are in use? How are assets identified?
- **If available / yes:** Use the inventory to select representative pilot devices.
- **If unavailable / no:** Manually inventory 3–5 approved devices; assign Pulse IDs rather than collecting hardware identifiers unnecessarily.
- **Priority:** Required for pilot

### 2. MDM
- **What it is:** Mobile device management: centrally installs apps, applies policies and inventories devices.
- **Why:** Makes deployment, permissions and updates easier.
- **Ask IT:** Do we have an MDM? Which product and what access is available?
- **If available / yes:** Use approved deployment and inventory features; reuse telemetry where suitable.
- **If unavailable / no:** IT manually installs a signed APK, enrolls each device and manages updates. Test background restrictions and visible foreground-service notification if needed.
- **Priority:** Optional

### 3. Zebra telemetry
- **What it is:** Zebra Data Service, VisibilityIQ or other existing diagnostic feeds.
- **Why:** May already collect battery, connectivity and device health metrics.
- **Ask IT:** Which services are enabled, licensed and accessible? What metrics and reporting cadence?
- **If available / yes:** Build a read-only adapter; check freshness and coverage.
- **If unavailable / no:** Build a minimal Android agent using permitted APIs; advanced metrics may remain unavailable.
- **Priority:** Optional

### 4. Heartbeat
- **What it is:** A small timestamped check-in from each device.
- **Why:** Detects when an expected active device stops reporting.
- **Ask IT:** Can a device send approved HTTPS requests regularly? What are shift, sleep and charging patterns?
- **If available / yes:** Use existing check-ins if sufficiently frequent, otherwise pilot an agent.
- **If unavailable / no:** If outbound access is blocked, use an approved internal collector. Without any permitted reporting path, live monitoring is blocked.
- **Priority:** Required for live monitoring

### 5. Wi-Fi and access points
- **What it is:** Signal strength (RSSI in dBm) and the wireless access point a device uses.
- **Why:** Helps distinguish weak coverage and shared network problems.
- **Ask IT:** Can we access approved Wi-Fi metrics and map AP identifiers to zones?
- **If available / yes:** Correlate device readings with controller telemetry.
- **If unavailable / no:** Use permitted device-side readings and manually map zones; mark unavailable fields unknown. Android permissions may restrict AP identifiers.
- **Priority:** Optional for heartbeat; needed for detailed Wi-Fi diagnosis

### 6. Latency and packet loss
- **What it is:** Latency is elapsed response time; packet loss is the fraction of test packets not received.
- **Why:** Detects degradation even when devices remain connected.
- **Ask IT:** Which internal and external endpoints may we test, and at what frequency?
- **If available / yes:** Measure approved endpoints separately and compare with baseline; use network tools for actual packet loss.
- **If unavailable / no:** Use permitted HTTPS timing and request failure rate, not mislabeled packet loss. Without approved targets omit active tests.
- **Priority:** Optional

### 7. Logiwa
- **What it is:** Warehouse application; may be native or browser-based.
- **Why:** Separates possible application slowdown from general connectivity problems.
- **Ask IT:** How is it accessed? Is there an approved health endpoint or vendor monitoring feed?
- **If available / yes:** Compare approved app endpoint timing against network checks; use read-only integration.
- **If unavailable / no:** Use IT-approved service status or manual incident reports; do not automate login or probe production without approval.
- **Priority:** Optional

### 8. Software updates
- **What it is:** Installed versions compared with IT-approved versions.
- **Why:** Flags devices that may need maintenance without assuming latest is approved.
- **Ask IT:** What Android, security patch and Logiwa versions are approved? How are updates delivered?
- **If available / yes:** Compare inventory against approved baseline by model.
- **If unavailable / no:** Maintain a manual approved-version list; mark unknown if installed version cannot be read. Browser-based Logiwa may not have a local app version.
- **Priority:** Optional

### 9. Battery and hardware
- **What it is:** Battery charge, temperature, degradation and scanner diagnostic signals.
- **Why:** Identifies device-specific maintenance needs.
- **Ask IT:** Which battery and hardware metrics are exposed by these models?
- **If available / yes:** Use supported Android/Zebra APIs or existing diagnostic feed.
- **If unavailable / no:** Collect only available metrics; charge percentage is not battery health. Use manual hardware checks for unsupported fields.
- **Priority:** Optional

### 10. Hosting and security
- **What it is:** Approved server, database, authentication and retention rules.
- **Why:** Protects device telemetry and prevents unauthorized access.
- **Ask IT:** Must data stay internal? Who can view it? What retention and authentication are required?
- **If available / yes:** Use approved infrastructure, per-device credentials, encrypted transport and role-based access.
- **If unavailable / no:** Keep demo fictional until an approved environment exists. Do not send real telemetry to personal hosting.
- **Priority:** Required for live pilot

### 11. Incident routing
- **What it is:** How IT receives, acknowledges and resolves alerts.
- **Why:** Prevents duplicate tickets and alert fatigue.
- **Ask IT:** What ticketing system and escalation rules are approved?
- **If available / yes:** Send deduplicated incident notifications through approved integration.
- **If unavailable / no:** Use dashboard-only alerts and manual ticket creation initially.
- **Priority:** Optional

### 12. Pilot approval
- **What it is:** Permission to test on a few devices during agreed conditions.
- **Why:** Validates battery impact, permissions, reporting reliability and value.
- **Ask IT:** Can we test 3–5 devices with IT oversight and a rollback plan?
- **If available / yes:** Measure detection time, false alerts, battery impact and duplicate ticket reduction.
- **If unavailable / no:** Continue simulated demo only until approved.
- **Priority:** Required for real devices

## Incident playbook
### Weak Wi-Fi on one scanner
- **Detection:** One device has sustained weak RSSI or high network latency.
- **Response:** Check device location, roaming, battery and compare nearby devices; do not assume hardware failure.

### Shared access point issue
- **Detection:** Several devices on the same AP degrade together.
- **Response:** Group into one suspected network incident; IT checks AP/controller and coverage.

### Logiwa slowdown
- **Detection:** App endpoint slows across devices while independent network checks remain normal.
- **Response:** Suspect application or its network path; verify vendor/service monitoring before assigning cause.

### Missing heartbeat
- **Detection:** An expected active device misses configured check-ins.
- **Response:** Check sleep, charging, power, network and collector health; absence alone does not identify cause.

### Fleet-wide silence
- **Detection:** Many devices stop reporting at once.
- **Response:** Check collector/backend and shared network first; avoid individual tickets.

### Outdated software
- **Detection:** Installed version differs from approved baseline.
- **Response:** IT verifies compatibility and schedules approved update; Pulse does not install updates.

### Battery or hardware warning
- **Detection:** Supported diagnostic reports abnormal condition.
- **Response:** IT inspects or swaps device/battery; do not infer battery degradation from low charge.

### Recovery
- **Detection:** Readings return to normal for an agreed sustained window.
- **Response:** Close or mark recovered, record duration and affected devices; retain incident history.

## Pilot plan
1. Obtain IT approval and inventory representative devices.
2. Choose existing telemetry or a signed Android agent; no MDM is not a blocker by itself.
3. Agree on permitted data, endpoints, hosting, credentials, reporting cadence and rollback.
4. Start with heartbeat, battery charge and permitted connectivity metrics; test sleep and offline buffering.
5. Establish baselines and tune sustained thresholds; distinguish unknown, inactive and unresponsive states.
6. Review false positives, detection time, battery impact and duplicate tickets before expanding.

## Security
No employee activity, shipment data, credentials or real telemetry in this public demo. Production requires IT-approved hosting, per-device authentication, access controls and retention. Never commit secrets. Do not bypass device restrictions.

## Meeting checklist
See [IT discovery checklist](docs/IT-DISCOVERY.md). Record answers, owners and follow-up actions in an approved private workspace, not this public repository.

## MDM implementation guide
See [MDM and Pulse](docs/MDM-GUIDE.md) for existing MDM integration, commercial MDM setup, unmanaged agent installation and the limitations of building a full in-house MDM.

## MDM in plain English
MDM is a central console for enrolling devices, distributing apps and managing policies. If IT already has one, use approved read-only telemetry and deploy Pulse Agent through it if needed. If not, IT can configure a commercial MDM or manually install a signed Kotlin Android agent on approved pilot devices. A full custom MDM is a separate project; Android Management API usage restrictions and enrollment/reset requirements must be reviewed. See the [full MDM guide](docs/MDM-GUIDE.md).

## Pulse Check-in companion
A tablet-friendly scanner checkout and return station. Employees select themselves from an approved roster integration, select their scanner, and choose a required reason when using a scanner other than their designated asset. Office staff need an authenticated view of current custody and timestamped history. Production requires approved employee roster API, scanner inventory and designated assignments, server-generated timestamps, atomic checkout/return transactions, authorization, audit history and retention. Employee selection alone is not authentication; use approved badge/PIN or supervised kiosk policy. No real employee data in public demo. See [companion specification](docs/CHECK-IN.md).

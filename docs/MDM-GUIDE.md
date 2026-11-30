# MDM and Pulse: implementation options

## What is MDM?
Mobile Device Management centrally enrolls company devices, manages approved apps, settings and security policies. EMM (Enterprise Mobility Management) is a broader term. Pulse is a monitoring and incident-detection system, not a full MDM.

## Option A: existing MDM
Ask IT for vendor, device coverage, licensing, API access, reporting frequency, supported Zebra models and approved app distribution. Use read-only inventory and diagnostics where available; deploy Pulse Agent through the MDM only if additional telemetry is needed. Do not assume MDM supplies real-time Wi-Fi or Logiwa metrics.

## Option B: configure an existing commercial MDM
IT selects a compatible provider, checks licensing and security, establishes a company-controlled tenant, defines a pilot group and policies, enrolls approved spare devices, deploys the signed agent and tests Logiwa/scanning before rollout. Fully managed enrollment can require factory reset; never reset operational devices without an authorized migration and rollback plan. Integrate only approved read-only APIs.

## Option C: no MDM — recommended starting point if none exists
Build a small Kotlin Android app using Android Studio. Start on an emulator or spare test device. Collect heartbeat, battery charge and permitted connectivity metrics. Enroll using a short-lived one-time token and issue revocable per-device credentials through an approved server. Use HTTPS, offline queue, backoff, explicit monitoring status and Android-compliant background scheduling; a foreground service may require a visible notification. IT manually installs signed APKs and manages updates. No remote wipe, policy enforcement or silent app installation. No live company data on the demo deployment.

## Option D: build a full MDM
This is a separate, significantly larger project involving privileged device policy enforcement, enrollment, app distribution, signed updates, audit logging, access control, recovery and ongoing OS compatibility. Google's Android Management API prohibits exclusively first-party in-house applications and monitoring-only solutions under its standard permissible usage terms; an exception would need explicit Google approval. Do not assume a free Google Cloud project permits this use. Fully managed device enrollment normally occurs on new or reset devices. A custom device policy controller is a distinct engineering path with platform and distribution limitations; it is not necessary for Pulse. Evaluate an established MDM before building one.

## Decision
Existing approved telemetry → reuse it. Existing MDM but insufficient telemetry → deploy minimal agent via MDM. No MDM → manual pilot if IT permits. No approved installation or reporting path → demo only.

## Questions for IT
- Are scanners already managed? By what platform?
- Can it distribute private signed APKs and supply read-only inventory?
- Are existing devices eligible for enrollment without reset?
- What reporting intervals and battery impact are acceptable?
- Who owns signing keys, server credentials, maintenance and incident response?

## Official references
- https://developers.google.com/android/management/permissible-usage
- https://developers.google.com/android/management/provision-device
- https://developers.google.com/android/management/introduction

All implementation options are proposals; no device management or live telemetry is implemented yet.

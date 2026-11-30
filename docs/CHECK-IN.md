# Pulse Check-in

## Workflow
Select employee from approved roster; display designated scanner; select actual scanner; if different require reason (designated scanner unavailable, charging, damaged, connectivity issue, supervisor reassignment, other). Other requires explanation. Confirm checkout. Return scanner when finished. Office view shows current holder, designated vs actual scanner, reason, checkout/return timestamps and history. Prevent simultaneous duplicate custody and require explicit return or authorized correction. 

## Integration questions
Ask owner of existing warehouse management app for approved roster API, stable employee IDs, authentication, active employee status, scanner inventory and assignment source. If no API, use an approved private roster import maintained by office. Never scrape or reuse credentials. Decide badge/PIN or supervised kiosk policy. Use server timestamps and transactions in production; retain audit trail and restrict office access. No real names or telemetry on public demo.

## Demo
Fictional employees and assets; local browser storage only. Office view on same browser demonstrates workflow, not cross-device sync. Production database and roster integration pending IT approval.

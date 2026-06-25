# Changelog

## [2.4.1] – 2026-06-11

- Fixed a race condition in the excursion event pipeline that was occasionally causing back-to-back carrier handoffs to get written out of order in the audit log — was only reproducible under load but still, yikes (#1337)
- Tightened up the DEA 222 document pre-generation logic so it no longer trips over shipments where the origin cold storage credential expired mid-transit; those now fall into a pending review queue instead of silently failing
- Minor fixes

---

## [2.4.0] – 2026-04-03

- Rewrote the IoT logger ingestion layer to handle the new FedEx sensor payload format after they changed their schema without telling anyone (#892); existing integrations should be unaffected but ping me if you see gaps in your deviation timeline
- Added configurable threshold profiles per substance class — you can now set different acceptable excursion windows for Schedule II vs. Schedule III shipments instead of using the global default for everything
- Carrier handoff timestamps now get reconciled against the logger telemetry instead of just trusting whatever the carrier API sends, which was... optimistic
- Performance improvements

---

## [2.3.2] – 2026-01-17

- Patched the state pharmacy board report exporter to correctly handle multi-jurisdiction shipments; previously it was only stamping the destination state on the header and a few auditors in Ohio were not happy about it (#441)
- The dashboard's deviation heatmap was rendering incorrectly for shipments longer than 72 hours — color scale was getting normalized per-segment instead of across the whole trip, making long hauls look cleaner than they were

---

## [2.2.0] – 2025-08-29

- Rolled out the credential rotation scheduler for cold storage facilities — you can now set expiry windows and get notified before a facility credential lapses rather than finding out during an audit
- Reworked how the system handles excursion documentation when a deviation is logged but subsequently falls back within spec; the generated report now captures the full out-of-range window with a resolution note instead of just... not mentioning it happened
- Swapped out the underlying job queue for the async doc generation workers; things should feel snappier on large shipment batches and we're no longer seeing the occasional stuck job at 2am (#788)
- Minor fixes
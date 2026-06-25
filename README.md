# FrostLine Registry
> Cold chain compliance for pharma wholesalers who don't want to explain a temperature excursion to the DEA at 2am.

FrostLine Registry tracks every temperature deviation, carrier handoff, and cold storage credential across controlled substance shipments in real time. It auto-generates the excursion documentation required by DEA Form 222 workflows and state pharmacy board audits before anyone even asks for it. Your QA team stops living in spreadsheets and starts actually sleeping.

## Features
- Real-time temperature deviation detection and automatic excursion flagging across the full shipment lifecycle
- Ingests and correlates data from up to 847 concurrent IoT logger endpoints without dropping a reading
- Direct integration with carrier manifest APIs so handoff chain-of-custody is never a manual entry
- Auto-generates audit-ready excursion reports formatted for state pharmacy board submission standards
- Cold storage credential tracking with expiration alerts. No surprises.

## Supported Integrations
Sensitech TempTale, Controlant, Dickson, FedEx Freight API, UPS Supply Chain, McKesson Connect, SAP Extended Warehouse Management, VaultBase Credentialing, ColdProof IoT, IQVIA Data Hub, NarxCheck, PharmaTrac Relay

## Architecture
FrostLine is built on a microservices backbone — each domain (ingestion, excursion detection, doc generation, audit trail) runs independently and fails independently. Sensor payloads land in MongoDB, which handles the write throughput from concurrent logger streams without breaking a sweat. Redis stores the long-term credential and carrier history so lookups stay fast across years of shipment records. The document generation service is a single-purpose engine I wrote from scratch because nothing else did exactly what I needed.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
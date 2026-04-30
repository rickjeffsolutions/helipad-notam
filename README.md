# HelipadNOTAM
> The only tool that takes FAA helipad compliance seriously — because the FAA certainly doesn't make it easy.

HelipadNOTAM automates the full lifecycle of private helipad airspace management: FAA registration, NOTAM filing, obstruction light compliance reporting, and instrument approach procedure coordination. Hospital flight coordinators and rooftop heliport operators get a single dashboard instead of seventeen overlapping government PDF forms and two phone calls that go to voicemail. It syncs directly with the FAA NOTAM system and sends automated expiry alerts so your airspace authorization never lapses mid-trauma-flight.

## Features
- Full FAA helipad registration lifecycle management, from initial 7480-1 submission to renewal
- Automated NOTAM filing with sub-90-second propagation to 43 connected FIS-B broadcast stations
- Direct integration with FAA NASR database for obstruction and airspace conflict pre-screening
- Obstruction light compliance reporting with scheduled audit logs and Part 77 surface calculations
- Expiry alert engine — configurable lead times, escalating notifications, never gets ignored

## Supported Integrations
FAA NOTAM System, NASR Subscriber File, Leidos Flight Service, ForeFlight, Garmin Pilot, AirMap, Jeppesen NavData, AvSynch, MedFlite Ops, Salesforce Health Cloud, PagerDuty, AeroMatrix

## Architecture
HelipadNOTAM is built on a Python/FastAPI backend decomposed into microservices for ingestion, notification, compliance scheduling, and NOTAM sync — each independently deployable and containerized via Docker Compose. Airspace conflict data and NASR snapshots are stored in MongoDB for fast geospatial querying against Part 77 surfaces. Redis handles all long-term compliance audit records and historical NOTAM archives. The frontend is a single-page React app that hits a GraphQL gateway, because REST wasn't expressive enough for the query shapes this domain demands.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
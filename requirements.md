# SolarTrack Management System (STMS) — Requirements

## Functional Requirements

### FR-01: Record solar energy generation (Owner: Siti)
Energy staff shall create one daily reading per existing project using the date and energy generated (kWh). Negative values, invalid dates, and duplicate project/date combinations shall be rejected.

### FR-02: View and analyse energy records (Owner: Siti)
Energy staff shall filter readings by project and inclusive date range. The system shall display records, a daily energy chart, and total recorded energy (kWh), or an empty state when no records exist.

## Non-Functional Requirements

### NFR-01: Performance (Owner: Siti)
The energy dashboard shall return required data within 2 seconds for at least 95% of 20 requests on the proposed local test environment with 1,000 records and one active user.

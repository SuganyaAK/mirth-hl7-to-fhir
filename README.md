# HL7 v2 ADT to FHIR R4 Patient: Mirth Connect Integration

A Mirth Connect channel that receives HL7 v2 ADT messages over TCP/IP (MLLP), filters them by event type, transforms the patient data into a FHIR R4 Patient resource, and delivers it to three places: a FHIR server over REST, Microsoft SQL Server, and a JSON file.

All three outputs are keyed on the patient's medical record number (MRN), so sending the same patient again, or sending an update, never creates a duplicate.

```mermaid
flowchart LR
    A["Sending system<br/>HL7 v2 ADT"] -->|"TCP/IP (MLLP)<br/>port 6661"| B["Source<br/>TCP Listener"]
    B --> C{"Filter<br/>A01 / A04 / A08<br/>and MRN present?"}
    C -->|no| X["Filtered"]
    C -->|yes| D["Transformer<br/>HL7 v2 PID to FHIR Patient"]
    D --> E["FHIR server<br/>HTTP PUT, conditional update"]
    D --> F["SQL Server<br/>insert or update by MRN"]
    D --> G["File Writer<br/>patient_MRN.json"]
```

## What it does

| Step | What happens |
|---|---|
| **Receive** | A TCP Listener in MLLP mode accepts HL7 v2.x messages on `127.0.0.1:6661` and sends back an HL7 ACK. |
| **Filter** | Only ADT **A01** (admit), **A04** (register) and **A08** (update) messages that include an MRN in PID-3 are accepted. Everything else is filtered. |
| **Transform** | A JavaScript transformer reads the PID segment and builds a FHIR R4 Patient resource. |
| **Deliver: FHIR** | An HTTP Sender sends the Patient to a FHIR R4 server with a **conditional update** (`PUT Patient?identifier=...`), which updates the patient if they exist or creates them if not. |
| **Deliver: SQL Server** | A Database Writer stores the patient in Microsoft SQL Server with **insert or update by MRN**. |
| **Deliver: file** | A File Writer saves the latest FHIR Patient as `patient_<MRN>.json`, overwriting the previous version. |

## Field mapping (HL7 v2 to FHIR R4)

| HL7 v2 field | Example | FHIR Patient element | Example | Notes |
|---|---|---|---|---|
| PID-3.1 | `MRN12345` | `identifier[0].value` | `MRN12345` | System `urn:main-hosp:mrn` |
| PID-5.1 | `DOE` | `name[0].family` | `DOE` | |
| PID-5.2 | `JOHN` | `name[0].given[0]` | `JOHN` | |
| PID-5.3 | `ALEXANDER` | `name[0].given[1]` | `ALEXANDER` | Left out when empty |
| PID-7.1 | `19800115` | `birthDate` | `1980-01-15` | `YYYYMMDD` to `YYYY-MM-DD` |
| PID-8.1 | `M` | `gender` | `male` | M, F, O, U to male, female, other, unknown |
| MSH-9.2 | `A08` | (stored in SQL as `LastEvent`) | `A08` | |

### Edge cases handled

- **No middle name.** If PID-5.3 is empty it is left out, instead of sending `"given": ["JOHN", ""]`. FHIR does not allow empty strings, so a server would reject the whole resource.
- **Unknown or missing sex code.** Anything outside M, F, O and U becomes `unknown`.
- **Missing birth date.** The FHIR `birthDate` is left empty and SQL Server stores `NULL` instead of a made-up date.
- **Repeat and update messages.** The FHIR server, the database and the file are all keyed on the MRN, so an A08 updates the same patient everywhere.


## How to run it

1. **FHIR server:** nothing to install. The channel sends to the public HAPI FHIR R4 test server (`https://hapi.fhir.org/baseR4`). To use your own server, change the URL in the HTTP Sender destination.
2. **SQL Server:** create the `HL7Lab` database and the `dbo.Patients` table, plus a login that can read and write it. Enable TCP/IP on port 1433 and turn on SQL Server authentication.
3. **Mirth Connect:** install Mirth Connect and the Administrator Launcher, then sign in. Add `db_password` to **Settings → Configuration Map** (the password is not stored in the channel file), import `ADT_to_FHIR_Patient.xml` and deploy it.
4. **Test:** send a sample message from `samples/` to `127.0.0.1:6661` (Dashboard → right-click the channel → **Send Message**).
5. **Check the results:**
   - FHIR: `https://hapi.fhir.org/baseR4/Patient?identifier=urn:main-hosp:mrn|MRN12345`
   - SQL: `SELECT * FROM HL7Lab.dbo.Patients;`
   - File: `patient_MRN12345.json` in the File Writer folder

Test data only: never send real patient data to the public HAPI FHIR test server.

## Troubleshooting notes

Problems I hit while building this, and how I fixed them:

| Problem | Cause | Fix |
|---|---|---|
| Every message was filtered | Rule Builder `Equals` is case-sensitive: the rule said `'epic'` but MSH-3 was `EPIC` | Matched the exact case |
| FHIR server could reject patients with no middle name | `"given": ["JOHN", ""]`, and FHIR does not allow empty strings | Only add the middle name when it exists |
| `TCP/IP connection to localhost, port 1433 has failed` | TCP/IP was disabled in SQL Server Express | Enabled TCP/IP, set port 1433, restarted the service, used `127.0.0.1` in the JDBC URL |
| `Login failed for user` (State 58) | SQL Server allowed Windows logins only | Switched to SQL Server and Windows Authentication mode |
| Login still failing | The Configuration Map password did not match, and the database name in the URL was wrong | Corrected both |
| JSON file kept growing | File Writer was set to append to the same file | Set "File exists" to Overwrite |


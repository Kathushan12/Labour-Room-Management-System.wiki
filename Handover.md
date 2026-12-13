# Handover document

What is handed over to Colombo South Teaching Hospital, Ward 18, and what the hospital and the
maintainer need to do next. Draft until the hospital names its contacts.

## 1. What is delivered

| Item                                      | Where                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------- |
| Source code                               | GitHub repository (`main` branch and release tags)                     |
| Installation and deployment guide         | [Installation and Deployment](Installation-and-Deployment)             |
| Operations runbook                        | [Operations Runbook](Operations-Runbook)                               |
| Downtime (paper) procedure                | [Downtime Procedure](Downtime-Procedure)                               |
| User guide (nurse, doctor, administrator) | `USER_GUIDE.md`                                                        |
| Quick reference cards                     | [Quick Reference Cards](Quick-Reference-Cards)                         |
| Training plan                             | [Training Plan](Training-Plan)                                         |
| Architecture and developer guide          | [Architecture and Developer Guide](Architecture-and-Developer-Guide)   |
| API reference                             | `API_REFERENCE.md`                                                     |
| Test report and traceability matrix       | [Test Report](Test-Report), [Traceability Matrix](Traceability-Matrix) |
| Hazard log (draft)                        | [Hazard Log](Hazard-Log)                                               |
| Privacy and security summary              | [Privacy and Security](Privacy-and-Security)                           |
| Release notes                             | [Release Notes](Release-Notes)                                         |

## 2. Access to transfer

| What                                                                                    | From                             | To                              | Done |
| --------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------- | ---- |
| GitHub repository ownership or admin rights                                             | project team                     | hospital maintainer             |      |
| Server or hosting account                                                               | — (not chosen yet)               | hospital IT                     |      |
| Domain name and HTTPS certificate                                                       | —                                | hospital IT                     |      |
| Production secrets (`LRMS_ENCRYPTION_KEY`, `LRMS_HMAC_KEY`, JWT, VAPID, CSRF, database) | created on the server at install | hospital IT, sealed backup copy |      |
| First administrator account                                                             | created at install               | ward administrator              |      |

No real patient data, production secret or real staff password is in the repository.

## 3. People (to be named)

| Role                                  | Name                                                                                                               | Contact |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------- |
| Hospital sponsor (consultant)         |                                                                                                                    |         |
| Ward product owner (sister in charge) |                                                                                                                    |         |
| Clinical safety lead                  |                                                                                                                    |         |
| Maintainer                            |                                                                                                                    |         |
| Hospital IT / network                 |                                                                                                                    |         |
| Project team (CO2307 Group 07)        | Thilan Pramuditha (frontend, testing), Kathushan T. (backend), Aeroshika T. and Inthusha M. (SRS, database design) |         |

## 4. Open items before go-live

1. Hosting decision and HTTPS setup (needed for locked-phone alerts and phone install).
2. Hazard workshop and clinical safety sign-off ([Hazard Log](Hazard-Log)).
3. Ward approval of the change requests in [Change Requests](Change-Requests) (care plan on the bed board,
   180 s alert timeout, clinical decisions start blank).
4. Load and soak test, device matrix on ward PCs and doctors' phones, security scan,
   backup-restore drill.
5. Usability sessions with 3–5 staff; training; pilot plan with paper in parallel.
6. Data processing agreement, privacy notice wording, retention and breach procedure.

## 5. Support during the pilot

Faults are reported to the maintainer with the time, the screen, what was done and the request ID
if one is shown. Critical faults (alerts not arriving, cannot sign in, data wrong): switch to the
paper procedure at once, then call the maintainer.

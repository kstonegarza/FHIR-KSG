# Second Look

Second Look is a patient-facing SMART on FHIR app. It reads a patient's record, notices a penicillin-family allergy, walks the patient through a plain-language version of the PEN-FAST screening tool, and lets the patient share the results with their care team as a printed summary or a SMART Health Link.

It runs as static pages on GitHub Pages and connects to the SMART Health IT R4 sandbox, which holds synthetic patients only.

## Launch instructions

**First URL to open:** https://kstonegarza.github.io/FHIR-KSG/launch.html

| Setting | Value |
| --- | --- |
| Sandbox | SMART Health IT R4 sandbox (`https://launch.smarthealthit.org`) |
| Launch mode | Standalone patient launch |
| Client ID | `my_web_app` (public; the sandbox does not require registration) |
| Redirect URI | `https://kstonegarza.github.io/FHIR-KSG/index.html` |
| Settings to enter | None. `launch.html` builds the sandbox launch URL for you. |

Steps:

1. Open the first URL above. Allow pop-ups for the site if the browser asks.
2. Choose **Sign in with your health record**. The SMART Health IT patient browser opens in a new window.
3. Search the patient browser for one of the test patients below by name, select them, and use the patient browser's submit button. For a first run, use **Penny Testpatient**.
4. The sandbox shows **Authorize App Launch** with the permissions Second Look requested. Choose **Approve**. The browser returns to `index.html`.

A successful launch shows **My record** with the patient's name, date of birth and record number, then cards for Allergies, Medications, Diagnoses, Immunizations and Results. For a patient 18 or older with a penicillin-family allergy, a **Penicillin allergy review** card appears above the record. **Sign out** clears the session; sign out before choosing another patient.

### Test patients

These synthetic patients were loaded into the SMART Health IT R4 sandbox for this app. Each one exercises a different path. The "Answer" column gives the history in the record, so you can answer the PEN-FAST questions the way that patient would.

| Patient | Born | Allergy on record | Answer / what to expect |
| --- | --- | --- | --- |
| Penny Testpatient | 1985-04-12 | Penicillin, hives | Standard path: the PEN-FAST prompt appears. Best first run. |
| Grace Nakamura | 1979-07-15 | Dicloxacillin, itchy rash in 2021, no mucosal involvement | Last 5 years: No; everything else: No. Low score. |
| Sofia Ramirez | 2001-10-04 | Piperacillin-tazobactam, hives in 2024, treated with antihistamine | Last 5 years: Yes; treatment: Yes. Score 3 of 5. |
| Marcus Delgado | 1972-08-03 | Penicillin, anaphylaxis in 1998, treated with epinephrine | Breathing or swelling: Yes. Shows "Please talk with your care team." |
| Helen Foster | 1949-01-26 | Amoxicillin-clavulanate, lip and tongue angioedema in 2019 | Breathing or swelling: Yes. Shows "Please talk with your care team." |
| James Whitfield | 1965-06-09 | Penicillin, Stevens-Johnson syndrome after ampicillin | Blisters or peeling skin: Yes. Shows "Please talk with your care team." |
| Daniel Brooks | 1960-03-22 | Nafcillin, acute interstitial nephritis in 2023 | Blood, kidneys or liver: Yes. Not scored as PEN-FAST; no risk category is given. |
| Tyler Whitman | 2008-03-02 | Penicillin V, serum sickness-like reaction in 2020 | Just turned 18, so the prompt appears. |
| Linda Park | 1990-02-17 | Amoxicillin, GI intolerance (nausea, diarrhea) | Recorded as an intolerance, not an allergy. The prompt still appears (see limitations). |
| Ava Chen | 2019-05-21 | Amoxicillin, childhood rash | Under 18: the allergy is highlighted but no PEN-FAST prompt appears. |
| Robert Okafor | 1958-11-30 | Penicillin, marked inactive and refuted (delabeled in 2025) | Allergy shows 'Removed after testing'; no PEN-FAST prompt. |

**Find patients by name, not by ID.** The public sandbox periodically removes test data, and the server assigns new patient IDs each time I reload it. Search by name and confirm the birth date. If a patient doesn't appear, the sandbox may have been cleared since the last reload; I reload the patients daily, so try again the next day.

All test patients are synthetic. I created them and loaded them into the public SMART Health IT R4 sandbox, where anyone can select them in the patient browser. Each carries the `HTEST` (test health data) security tag and an identifier in the `urn:btc:student-test` system. That identifier stays the same across reloads, so each upload updates existing records instead of creating duplicates.

## Requirement 1: Working app and clear purpose

**Who it is for:** adult patients who have a penicillin allergy listed in their record.

**Problem:** about 1 in 10 people in the U.S. report a penicillin allergy, but most are not allergic when tested. The label often leads to second- or third-line antibiotics. Clinicians rarely have time to reassess it, so Second Look lets the patient start that conversation.

**What the user can do:**

- See their own allergies, active medications, active diagnoses, immunizations and vital signs, read live from the FHIR server.
- Answer a short, plain-language PEN-FAST questionnaire when a penicillin-family allergy is on record.
- Review a summary labeled for their care team, then copy it, print it, or include it in a SMART Health Link with a QR code.

**What was added beyond the starter app:** the starter app signed in and showed the Patient resource. Second Look adds:

- Six more FHIR searches and a patient-friendly record view, with loading, empty and error states for each card.
- Penicillin-family allergy detection and an age check that decide when to offer the screen.
- The PEN-FAST questionnaire, scoring, and a care-team summary.
- A SMART Health Link that packages the record as an International Patient Summary style FHIR document, with optional PEN-FAST answers as a `QuestionnaireResponse`.
- A patient picker that opens the full sandbox patient browser instead of the 10-patient login list.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`). All requests go through the authorized `client` returned by `FHIR.oauth2.ready()` in `index.html`.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, birth date and MR-type identifier in the patient band. `birthDate` decides whether the PEN-FAST screen is offered (18 or older). |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergy card. Each allergy's code text and display are matched against penicillin-family drug names; a match shows the PEN-FAST prompt. |
| MedicationRequest | `MedicationRequest?patient={id}&status=active` (adds `&_include=MedicationRequest:medication` for the health link) | Medications card and health link Medications section. |
| MedicationStatement | `MedicationStatement?patient={id}&status=active` | Medications card, combined with MedicationRequest results, and the health link Medications section. |
| Condition | `Condition?patient={id}&clinical-status=active` | Diagnoses card and health link Problems section. |
| Immunization | `Immunization?patient={id}&_sort=-date&_count=100` | Immunizations card and health link section. |
| Observation | `Observation?patient={id}&category=vital-signs&_sort=-date&_count=100` | Results card and health link Results section. |

**How they relate:** every search uses the patient id from the authorized client (`client.patient.id`), so each resource references the same Patient. The app builds the health link from these responses as a FHIR `Bundle` of type `document`. Its first entry is a `Composition` (LOINC 60591-5, patient summary) with one section per resource type, each pointing to the resources it holds. When the patient opts in, a `QuestionnaireResponse` with `subject` set to the Patient is added in its own section.

Code: the searches are `loadAllergies`, `loadMedications`, `loadMedicationStatements`, `loadConditions`, `loadImmunizations` and `loadResults` in `index.html`; the document is built in `buildPatientSummaryBundle`.

## Requirement 3: SMART workflow and settings

The app uses [fhirclient.js 3.0.1](https://github.com/smart-on-fhir/client-js) (`FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`).

| Setting | Value in code | Explanation |
| --- | --- | --- |
| Launch type | Standalone patient launch (`launchOptions[0] = 3` in `launch.html`) | The patient opens the app directly, not from inside an EHR. The server comes from the `iss` the app supplies. Patient context comes from the sandbox after sign-in: the selected patient's id is placed in the launch options, and the token response returns it as `patient`. |
| FHIR server base URL (`iss`) | `sandboxIss` in `launch.html` | The SMART Health IT R4 sandbox URL, with the launch options encoded in it. fhirclient discovers the authorization and token endpoints by requesting `{iss}/.well-known/smart-configuration`, falling back to the server's CapabilityStatement. |
| Client ID | `my_web_app` | Public identifier for the app, sent with the authorization request. A client secret is a private password for confidential server-side apps; this browser app has none because a browser cannot keep one secret. An access token is the short-lived credential the server issues after the patient approves. |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/MedicationStatement.read patient/Condition.read patient/Immunization.read patient/Observation.read` | `launch/patient` asks for a patient context in a standalone launch. `openid fhirUser` returns who signed in. Each `patient/X.read` allows reading one resource type for that patient only, including medication statements. There are no write scopes, so the app cannot change the record. A server may grant fewer scopes than requested; each card loads independently, so a denied resource shows an error on that card while the rest of the record loads. |
| Redirect URI | `index.html` (resolved to the full URL above) | Where the browser returns after authorization, carrying the authorization code. It must match the URI registered with the authorization server, so codes are only delivered to the app's own address. |
| Starting authorization | `FHIR.oauth2.authorize({...})` in `launch.html` | Discovers the server's endpoints, saves state in session storage, adds PKCE when the server supports it, and redirects the browser to the authorization server. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` | Reads the `code` and `state` from the returning URL, exchanges the code for an access token at the token endpoint, and returns a `client` that attaches the token to every FHIR request. |

**Flow:** `launch.html` calls `authorize()` → browser goes to the sandbox authorization server → patient is selected and approves → browser returns to `index.html?code=...&state=...` → `ready()` exchanges the code for an access token (with the patient id) → `client.patient.read()` and `client.request(...)` send authorized FHIR requests for that patient.

Note: before sign-in, `launch.html` looks up the chosen patient's name on the open R4 server only to show "Signing in as …". All record data in the app comes through the authorized client.

## Requirement 4: Accurate and understandable information

- Each card shows a loading message, then the data, an empty state, or an error. A failed search says "We couldn't load …" for that card only.
- Empty states describe what was returned, not a clinical conclusion. An empty allergy search shows "No allergy on record." It never shows "no known allergies," because missing records do not mean the patient has no allergies.
- The Medications card combines two searches. If one fails, it says "Some of your medications couldn't be loaded, so this list may be incomplete" instead of showing a short list as if it were complete. It shows "No active medications are recorded" only when both searches succeed and find nothing.
- Missing fields show "Not recorded" (for example "Reaction not recorded" or "Directions not recorded") instead of being left blank.
- Health link sections with no data carry a FHIR `emptyReason` and a sentence saying no records are available.
- The PEN-FAST result gives the patient a next step, not a verdict. The score is labeled "Score for your care team (not a diagnosis)," and a line shows which "Not sure" answers were counted as yes. If the severe-reaction answer is "Not sure," the score is not calculated. Reactions affecting the blood, kidneys or liver are asked about but not scored, because PEN-FAST was not validated for them.

Display limitations:

- Only active medications and active conditions are shown; observations are limited to vital signs; immunizations and observations are limited to the 100 most recent.
- Penicillin allergies are found by matching drug names in the allergy text, not by coded RxNorm or SNOMED value sets.
- The penicillin check skips inactive, resolved and refuted allergies, but it does not yet distinguish an intolerance from an allergy, so Linda Park's GI intolerance still triggers the PEN-FAST prompt.
- PEN-FAST was validated with clinician-taken histories in adults. Patient-reported answers can be inaccurate, so the result is for care-team review only.

## Requirement 5: Responsible development

**Synthetic data:** the app connects only to the SMART Health IT R4 sandbox, which contains synthetic patients. The SMART Health Link demo service is public; use sample data only.

**Secret protection:**

- The repository contains no client secret, password, API key or access token. The client ID is a public value.
- fhirclient keeps the authorization state and access token in the browser's session storage at runtime. **Sign out** clears session storage, and closing the tab removes it.
- Saved PEN-FAST answers live only in session storage for that tab.
- The health link is encrypted in the browser (JWE, `dir` + `A256GCM`) before upload. The decryption key travels only in the link's `#` fragment, which browsers do not send to the server. The demo service's per-link management token is used once in memory and not stored.
- The recording and this README use synthetic data only and show no tokens.

**Limitations:**

- Read-only: the app cannot save answers to the record or remove an allergy label.
- Sharing depends on the patient printing the summary or showing the link.
- Session storage only: answers are lost when the tab closes.
- The health link has no passcode or expiry and uses a public demo server, so it is not suitable for real patient data.
- Penicillin detection uses name matching; PEN-FAST is offered to adults only.

## Requirement 6: "Kill the Clipboard" feature

**What it shares:** the patient's demographics, allergies, active medications, active diagnoses, immunizations and vital signs, plus the PEN-FAST answers and score if the patient ticks the opt-in box.

**How it works:** **Create health link** fetches the resources, builds an International Patient Summary style FHIR `document` Bundle (with an optional `QuestionnaireResponse`), encrypts it in the browser, uploads the encrypted file to the `api.vaxx.link` demo service, and shows a link and QR code. The recipient opens the link or scans the QR code, and the SMART Health Link viewer (`viewer.tcpdev.org`) decrypts and displays the summary.

**How it reduces repeated collection:** instead of writing allergy history and medications on an intake form at each visit, the patient shows a QR code, and the care team receives structured FHIR data, including the screening history behind the penicillin allergy.

**Works now:** creating the encrypted link and QR code, and opening it in the demo viewer.

**Planned:** sending the results to the care team through the patient portal (saving the `QuestionnaireResponse` and creating a task or message for the clinic), a passcode and expiry on links, and a production link host.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Sign-in page, patient picker and `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target, `FHIR.oauth2.ready()`, record view, PEN-FAST screen and SMART Health Link. |
| `health.html` | Static hosting smoke check. |
| `prompts/` | Prompts I wrote to direct an AI coding assistant during development. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [PEN-FAST development and validation study (Trubiano et al., JAMA Intern Med 2020)](https://pubmed.ncbi.nlm.nih.gov/32176248/)
- [CDC: Clinical Features of Penicillin Allergy](https://www.cdc.gov/antibiotic-use/hcp/clinical-signs/index.html)
- [CMS Health Tech Ecosystem: Kill the Clipboard](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)

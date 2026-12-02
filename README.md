# Second Look

A patient-facing SMART on FHIR app for GitHub Pages. Patients sign in through the SMART Health IT R4 sandbox to view their record.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows patient details and health record sections, and can create a SMART Health Link. |
| `launch.html` | Patient sign-in page and patient selector. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Penicillin allergy review

Patients age 16 or older with a penicillin-family allergy on record can complete a patient-friendly PEN-FAST screen. The score and answers are for care-team review only. The screen does not diagnose an allergy, tell a patient to take penicillin, or change the allergy record.

Answers are not shared automatically. If patients choose **Close and save**, the latest answers stay in that browser tab's session storage and are cleared when they sign out or close the tab. When creating a SMART Health Link, patients may explicitly opt in to include the saved answers as a FHIR `QuestionnaireResponse`; the score is included only when calculable and is labeled for care-team review, not diagnosis. The answers are never written back to the EHR. Summary sections with no records state that no data is available rather than appearing blank. Patients can also copy or print a summary to share with their care team.

The patient education is based on CDC information about reported penicillin allergies, allergy evaluation, and the role of penicillin in treatment:

- [CDC: Clinical Features of Penicillin Allergy](https://www.cdc.gov/antibiotic-use/hcp/clinical-signs/index.html)
- [CDC: Managing Persons Who Have a History of Penicillin Allergy](https://www.cdc.gov/std/treatment-guidelines/penicillin-allergy.htm)
- [PEN-FAST development and validation study](https://pubmed.ncbi.nlm.nih.gov/32176248/)

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html`, choose a sample patient, and sign in. The app returns to `index.html` and loads the patient's record.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` opens the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) patient selector. The app requests read access to Patient, AllergyIntolerance, MedicationRequest, Condition, Immunization, and Observation resources. The sandbox sends the browser back to `index.html`, and `FHIR.oauth2.ready()` completes sign-in. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## SMART Health Link

After signing in, choose **Create health link** to build an encrypted FHIR document Bundle and a QR code. Encryption happens in the browser using the SMART Health Links JWE format. The encrypted file is uploaded to the public `api.vaxx.link` demo service, and the link opens in the SMART Health Link demo viewer. Anyone with the complete link can decrypt and view the summary. Share it privately and use sample data only; this demo service is not intended for real patient information.

The health link includes the signed-in patient's demographics and the diagnoses, allergies, active medications, immunizations, and vital-sign observations returned by the sandbox. The [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) describes the interoperable link and encryption format.

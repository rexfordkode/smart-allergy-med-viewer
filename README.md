# Patient Allergy & Medication Viewer

A browser-based SMART on FHIR app built with the [fhir-client](https://github.com/smart-on-fhir/fhir-client) JavaScript library. After a SMART launch, the app loads the current patient and displays their demographics, allergy intolerances, medication requests, and observation results.

## Launch

1. Serve the repository over HTTP (e.g., `python3 -m http.server 8000` from the repository root), or open `launch.html` directly in a browser.
2. Open `launch.html`. It calls `FHIR.oauth2.authorize` with `clientId: "my-allergy-med-viewer"`, the scopes `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Observation.read`, and an issuer defaulting to the standard SMART sandbox (`https://launch.smarthealthit.org/v/r4/fhir`). A custom issuer can be passed via `?iss=<issuer>`. After signing in, the app is redirected back to its index page.
3. Sign in with the SMART sandbox identity and launch as the intended patient.
4. After authorization, you are redirected to `index.html`, which waits for the FHIR client (`FHIR.oauth2.ready()`) and then loads the patient, allergies, medications, and observations.

## Requirements

**Requirement 1:** The current patient's demographics (name, date of birth, gender) are read via `client.patient.read()` and displayed.

**Requirement 2:** The patient's allergy records (`AllergyIntolerance?patient=...`) are read and displayed, showing each record's substance (code text or coding display) and clinical status. When allergy information is missing or cannot be retrieved, the app shows "No allergies recorded" and does not automatically assume "No Known Allergies."

**Requirement 3:** The patient's medication records (`MedicationRequest?patient=...`) are read and displayed, showing each medication's name and status. When no medication orders are returned, the app shows "No medication orders found" instead of an error.

**Requirement 4:** When allergy information is missing or cannot be retrieved, the app explicitly shows "No allergies recorded" and does not assume "No Known Allergies."

**Requirement 5:** When no medication orders are returned or medication records cannot be retrieved, the app shows "No medication orders found" instead of an error.

**Requirement 6:** Not applicable

## Features

After SMART authentication, the app displays:

- **Patient Demographics** — Name, date of birth, gender, and calculated age
- **Allergy Intolerances** — Substance name and clinical status for each allergy; shows "No allergies recorded" when none are present
- **Medication Requests** — Medication names and status; shows "No medication orders found" when none are present
- **Observation Results** — Height, blood pressure (systolic/diastolic), HDL, and LDL cholesterol values with units and dates
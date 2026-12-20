
# MedNexus

## Laboratory Specimen Prioritization and Review

**Developer:** Samantha Groves  
**Program:** HL7 Break the Code – Fall 2026

## Application Overview

MedNexus is an educational healthcare informatics prototype designed to improve the visibility of STAT and critical laboratory specimens and demonstrate patient information sharing using SMART on FHIR.

As a medical laboratory scientist, I recognized the importance of identifying urgent specimens so they do not get lost among routine specimens during periods of high laboratory workload. My goal is to support timely specimen review, improve communication, and potentially improve laboratory turnaround time (TAT).

## Intended Users

- Medical laboratory scientists
- Laboratory personnel
- Nurses
- Providers
- Patients using the International Patient Summary feature

## Launch the Application

[Open MedNexus](https://samgroves2009.github.io/MedNexus/dashboard.html)

[View Source Code](https://github.com/samgroves2009/MedNexus/tree/mednexus-development)

The application is hosted on GitHub Pages. No local installation is required.

## Key Features

### Laboratory Worklist

- Prioritization of STAT and emergency department specimens.
- Dynamic turnaround-time tracking in minutes.
- Color-coded turnaround-time indicators:
  - Green: Within limits.
  - Yellow: Approaching limit.
  - Red: Attention required.
- Laboratory result flags:
  - HH: Critically high.
  - LL: Critically low.
  - D: Delta check.
- Access to simulated patient history, diagnoses, previous results, and comments.
- Critical-result communication draft log, including recipient, notification time, laboratory scientist, and read-back confirmation.

### International Patient Summary (IPS)

The patient-facing IPS feature retrieves synthetic patient information from the SMART Health IT FHIR R4 sandbox and displays it in a readable format.

The application includes the following FHIR resources:

| FHIR Resource | Information Displayed |
| --- | --- |
| Patient | Patient demographics |
| Condition | Problems and diagnoses |
| AllergyIntolerance | Allergies and intolerances |
| MedicationRequest | Medication orders |
| Immunization | Vaccination information |
| Observation | Results and observations |

Patients can generate a SMART Health Link and QR code to share their summary through an external viewer.

## Instructions for Reviewers

### Laboratory Dashboard

1. Open the MedNexus application using the application link above.
2. Review the active specimen worklist.
3. Observe the priority indicators, laboratory flags, and turnaround times.
4. Select a specimen to review patient history, previous results, and communication documentation.
5. Return to the dashboard.

### SMART on FHIR Patient Launch

1. Select International Patient Summary (IPS) from the MedNexus dashboard.
2. Click Browse patients.
3. Select a synthetic patient from the SMART Health IT patient browser.
4. Confirm your selection using the patient browser's submission button.
5. Review the authorization screen.
6. Select Approve to grant the requested access or Deny to reject the authorization request.
7. Following approval, review the International Patient Summary.
8. Select Create health link to generate a SMART Health Link and QR code.
9. Open the shared summary using the SMART Health Link viewer.
10. Select Sign out when finished.

A successful launch displays the selected patient's demographics, problems, allergies, medications, immunizations, and available results.

Allow browser popups if the patient selection window is blocked.

## SMART on FHIR Configuration

| Configuration | Value |
| --- | --- |
| Launch Mode | Standalone SMART Launch |
| FHIR Version | R4 |
| Sandbox | SMART Health IT |
| Client ID | my_web_app |
| Redirect URI | https://samgroves2009.github.io/MedNexus/ips.html |
| Authorization | OAuth 2.0 with PKCE |
| FHIR Permissions | Patient-specific read access |
| Hosting | GitHub Pages |

The application dynamically constructs the sandbox issuer URL based on the selected patient. The SMART on FHIR client library manages authorization and token exchange.

No additional configuration values need to be entered by the reviewer.

### Requested Scopes

- launch/patient
- openid
- fhirUser
- patient/Patient.read
- patient/Condition.read
- patient/AllergyIntolerance.read
- patient/MedicationRequest.read
- patient/Immunization.read
- patient/Observation.read

## Project Files

| File | Purpose |
| --- | --- |
| dashboard.html | Laboratory specimen worklist, prioritization, and review |
| launch/ips-launch.html | Synthetic patient selection and SMART authorization |
| ips.html | FHIR data retrieval, patient summary, SMART Health Link, QR code, and sign-out |
| health.html | GitHub Pages hosting check |
| README.md | Application documentation |
| .nojekyll | Static GitHub Pages hosting configuration |

## Testing and Verification

The following functions were tested during application development:

- Dynamic turnaround-time updates and color changes.
- Patient selection from the SMART Health IT sandbox.
- Authorization approval and denial.
- Retrieval and display of FHIR resources.
- PKCE challenge and verifier presence.
- SMART Health Link and QR code generation.
- Viewing the shared patient summary on another device.
- Sign-out and prevention of previous patient record access using the browser Back button during the tested session.

## Privacy, Security, and Limitations

MedNexus is an educational prototype that uses fictional laboratory records and synthetic sandbox patient data only.

- No clinical actions or laboratory results are transmitted to a live healthcare system.
- Laboratory communication documentation is maintained as a local draft.
- A mandatory communication documentation hard stop has not been implemented.
- The laboratory worklist and SMART sandbox records are separate demonstrations.
- The IPS displays available information and should not be considered a complete medical history.
- Signing out clears the local patient view and session information but does not revoke previously generated health links.
- Clinical outcomes and turnaround-time improvements have not been formally measured.
- Additional development, security testing, and validation would be required before clinical implementation.

Do not enter or use real patient information.

## Future Improvements

- Mandatory critical-result communication documentation before verification.
- Integration with a laboratory information system or electronic health record.
- Improved prioritization based on critical-result flags.
- More detailed handling of unavailable or incomplete FHIR data.
- Evaluation of laboratory turnaround time and workflow efficiency.

## Standards and References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [SMART on FHIR App Launch](https://hl7.org/fhir/smart-app-launch/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
- [SMART Health Link Viewer](https://viewer.tcpdev.org/)

## Acknowledgments

MedNexus builds upon the SMART Patient App starter project provided through the HL7 Break the Code program. The laboratory workflow, MedNexus branding, integrated navigation, patient selection, and sign-out improvements were developed as part of this educational project.

---

MedNexus | HL7 Break the Code | Educational Prototype
plement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

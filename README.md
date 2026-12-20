![Icon](./public/icon.png)

# ExpoEHR - Electronic Health Record

![TypeScript](https://img.shields.io/badge/TypeScript-6.x-007ACC.svg)
![React](https://img.shields.io/badge/React-19.x-61DAFB.svg)
![Expo](https://img.shields.io/badge/Expo-57.x-1C1E24.svg)

![React Native](https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34)

## Setup

```sh
git clone https://github.com/expo-cbt/expo-ehr.git
cd expo-ehr
```

```sh
pnpm install
npx expo start
# npx expo start -c --web
```

## Build

#### EAS Development Build (Android)

```sh
eas build --profile development --platform android
npx expo start --dev-client
```

## Documentation

**Job Title:** Health Information Systems & Informatics Engineer (HISIE)

**Specialization:** Healthcare Data Quality & Governance

**Summary:** Ensure patient and operational data is accurate, complete, secure, and compliant across health systems.

**Responsibilities:**

- Define and enforce data quality rules (completeness, accuracy, consistency, timeliness, uniqueness)
- Build and monitor data quality dashboards and automated validation checks
- Maintain the data dictionary, catalog, and lineage documentation
- Manage master patient index (MPI) and duplicate record resolution
- Establish data ownership and stewardship roles and run a governance council
- Enforce access control, retention, and audit policies for PHI/PII
- Ensure compliance with NDPA (Nigeria), HIPAA, and GDPR where applicable
- Support interoperability standards (HL7 FHIR, ICD-10, SNOMED CT, LOINC)
- Investigate data incidents and drive root-cause fixes with engineering and clinical teams
- Report quality metrics and risks to leadership

**Requirements:**

- Bachelor's degree in Health Informatics, Computer Science, Statistics, or related field
- 3+ years in data quality, governance, or data engineering (healthcare preferred)
- Strong SQL and Python; experience with dbt, Great Expectations, or similar tools
- Knowledge of EMR/EHR systems and health data standards
- Familiarity with catalog and governance tools (e.g., Collibra, DataHub, Purview)
- Understanding of data privacy and regulatory frameworks

**Nice to have:**

- DAMA-DMBOK or CDMP certification
- Experience with DHIS2 or public-health reporting systems
- Experience with BI tools (Power BI, Tableau, Metabase)

**KPIs:**

- Data quality score per domain
- Duplicate patient record rate
- Time to resolve data incidents
- Policy compliance and audit pass rate

## **HL7 x FHIR**

Both are healthcare data standards that allow different healthcare software systems to exchange and understand medical information.

**1. HL7 (Health Level Seven)**

- A set of international standards for exchanging healthcare information between systems.
- Connects hospital systems, laboratories, pharmacies, billing platforms, and electronic medical records.
- Common versions include HL7 v2 and HL7 v3.
- HL7 v2 commonly uses structured messages to transfer patient and clinical information.

**2. FHIR (Fast Healthcare Interoperability Resources)**

- A modern HL7 standard for exchanging healthcare data.
- Uses REST APIs and formats such as JSON and XML.
- Organizes healthcare information into resources such as:
  - Patient
  - Practitioner
  - Observation
  - Encounter
  - Medication
  - DiagnosticReport
  - Condition

**Key Difference**

| HL7                                           | FHIR                                             |
| --------------------------------------------- | ------------------------------------------------ |
| Broader family of healthcare standards.       | A specific modern HL7 standard.                  |
| Often uses message-based communication.       | Primarily uses API-based communication.          |
| HL7 v2 commonly uses pipe-delimited messages. | Uses JSON or XML resources.                      |
| Widely used in existing hospital systems.     | Designed for modern healthcare interoperability. |

**Why They Matter for a Health Informatics Systems Engineer**

You use HL7 and FHIR to:

- Integrate hospital management systems.
- Connect laboratories with hospitals.
- Exchange patient records between healthcare providers.
- Build interoperable EHR/EMR applications.
- Develop healthcare APIs.
- Enable secure healthcare data exchange.

**Recommended learning priority:** HL7 v2 → FHIR → REST APIs → FHIR resource modelling → FHIR implementation and integration.

Official documentation: [HL7 FHIR Documentation](https://hl7.org/fhir/?utm_source=chatgpt.com).

## HIPAA

**HIPAA** stands for the **Health Insurance Portability and Accountability Act of 1996**. It is a federal law that protects the privacy and security of individuals' health information.

It primarily applies to healthcare providers, health plans, healthcare clearinghouses, and their business associates.

**5 Key HIPAA Rules and Requirements**

| Rule                         | What it covers                                                                                |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| **Privacy Rule**             | Protects patients' personal health information (PHI).                                         |
| **Security Rule**            | Requires safeguards for electronic protected health information (ePHI).                       |
| **Breach Notification Rule** | Requires notification following certain breaches of unsecured PHI.                            |
| **Enforcement Rule**         | Establishes investigations, penalties, and enforcement procedures.                            |
| **Omnibus Rule**             | Extends certain HIPAA obligations to business associates and strengthens privacy protections. |

**What information does HIPAA protect?**

Protected Health Information (PHI) includes:

- Patient names and addresses.
- Medical records and diagnoses.
- Prescription and medication information.
- Social Security numbers connected to health information.
- Insurance and billing information.
- Medical test results.

**Examples of HIPAA violations**

- An employee accessing a patient's medical records without authorization.
- Sharing patient information with unauthorized individuals.
- Discussing patient diagnoses in public areas.
- Sending medical records to the wrong recipient.
- Failing to properly secure electronic patient information.

**HIPAA in education**

HIPAA and FERPA can overlap, but they are not interchangeable.

**Important distinction:**

- **FERPA** generally governs education records maintained by schools.
- **HIPAA** generally governs protected health information held by covered healthcare entities.

For example, student health records maintained by a school are generally governed by FERPA, not HIPAA.

**Official resource**

[U.S. Department of Health and Human Services – HIPAA](https://www.hhs.gov/hipaa/index.html?utm_source=chatgpt.com)

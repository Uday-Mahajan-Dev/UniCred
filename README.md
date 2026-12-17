# UniCred

### Universal Credential Intelligence Platform

![Flutter](https://img.shields.io/badge/Flutter-App-02569B?logo=flutter)
![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase)
![Status](https://img.shields.io/badge/Status-Prototype-2ea44f)

UniCred is a digital credential ecosystem for secure issuance, instant verification and intelligent analysis of certificates. It connects citizens, issuing institutions, employers and administrators on one platform, turning static certificates into verifiable, career relevant assets.

**Web prototype:** [unicredukm.netlify.app](https://unicredukm.netlify.app)
&nbsp;|&nbsp;
**Android build:** [Download APK](https://drive.google.com/drive/folders/1jeFUFNS7Q-vV3BEiIsjXpw5HKXPS7vqR?usp=sharing)

## Demo accounts

The prototype ships with seeded demo data. Use these accounts to explore each role.

| Role | Email | Password |
|:---|:---|:---|
| Citizen | citizen@demo.com | 123456 |
| Issuer | issuer@university.com | 123456 |
| Employer | employer@company.com | 123456 |

## Roles

| Role | Capabilities |
|:---|:---|
| Citizen | Digital credential wallet, AI analysis of certificates, skill extraction, career recommendations, skill gap detection, ATS friendly resume generation, QR based sharing with employers |
| Issuer | Register an organisation, issue digital certificates directly into citizen wallets, review verification requests, issuance analytics |
| Employer | Search candidates by skill, verify credentials instantly by QR, view verified candidate profiles |
| Admin | Platform monitoring, issuer management, ecosystem governance, system analytics |

## AI features

* **Credential analysis** that reads stored certificates and extracts skills
* **Career intelligence** with path recommendations, certification suggestions and skill gap detection
* **Resume builder** that combines stored credentials, extracted skills and user details into an ATS friendly resume

## User journeys

**Citizen:** register, receive credentials into the wallet, run AI analysis, review skills and career suggestions, generate a resume, share credentials with employers.

**Issuer:** register the organisation, issue certificates, certificates land in citizen wallets, monitor issuance analytics.

**Employer:** search candidates, verify credentials, review verified profiles, make hiring decisions.

## Architecture

```
Users (Citizen, Issuer, Employer, Admin)
        |
Authentication (Firebase Auth)
        |
Credential store (Cloud Firestore)
        |
AI analysis engine
        |
Career insights and verification
        |
Analytics dashboards
```

## Technology

| Layer | Technology |
|:---|:---|
| Client | Flutter, Material design |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| AI and ML | Python, TensorFlow, PyTorch, large language models |
| Hosting | Netlify (web prototype) |

## Project structure

```
lib/
  models/       Credential data model
  screens/
    citizen/    Wallet, dashboard, profile, AI resume builder, QR share
    issuer/     Dashboard, issue credential, issued records, analytics, verify requests
    employer/   Dashboard, verify credential, profile
  services/     Demo data
  widgets/      Shared UI components
```

## Running locally

```bash
flutter pub get
flutter run
```

## Vision

UniCred aims to become a shared credential infrastructure where organisations in any industry can issue verifiable credentials, and individuals can turn those credentials into opportunities and well documented professional profiles.

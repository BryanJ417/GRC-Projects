# GRC Risk Register Project: Law Firm Simulation

A Governance, Risk and Compliance (GRC) assessment of a fictional mid-sized law firm. It identifies, scores and
treats cybersecurity risks using:

- NIST SP 800-30 (Guide for Conducting Risk Assessments)
- NIST SP 800-53 Rev. 5 (Security and Privacy Controls)
- Qualitative risk scoring (likelihood × impact)

The deliverables are an Excel risk register, a risk heatmap and a short written summary.

## Organization profile (simulated)

| | |
|---|---|
| Name | Hamilton & Cole LLP |
| Industry | Legal services |
| Employees | ~120 |
| Environment | Microsoft 365, internal document management, HR database, laptops, VPN |
| Security drivers | ABA professional conduct rules on protecting client information, state and federal privacy laws, GDPR (international clients) |

## 1. Asset inventory

Assets are rated for confidentiality, integrity and availability (CIA).

| ID | Asset | Type | Owner | C | I | A |
|---|---|---|---|---|---|---|
| A1 | Client case files | Data | Legal | High | High | Medium |
| A2 | Billing system | Application | Finance | Medium | High | Medium |
| A3 | Document management system (DMS) | Application | IT | High | High | High |
| A4 | HR records | Data | HR | High | Medium | Medium |
| A5 | Email system (Microsoft 365) | Service | IT | High | Medium | High |
| A6 | Attorney laptops | Hardware | IT | High | Medium | Medium |
| A7 | VPN access | Network service | IT | High | High | High |

Workbook sheet: `Asset Inventory`

## 2. Risk identification

Each risk pairs an asset with a threat and the vulnerability that exposes it.

| Risk | Asset | Threat | Vulnerability | Potential impact |
|---|---|---|---|---|
| R1 | Client case files | Ransomware | No offline backups | Data loss, confidentiality breach |
| R2 | Email system | Phishing | No MFA, weak training | Credential theft, data exposure |
| R3 | Attorney laptops | Device theft | No encryption | Unauthorized data access |
| R4 | DMS | Insider threat | Excessive permissions | Unauthorized access |
| R5 | VPN | Brute-force attack | Weak password policy | Unauthorized network access |
| R6 | HR records | Data breach | Misconfigured permissions | PII exposure |
| R7 | Billing system | System downtime | No redundancy | Billing disruption |

Workbook sheet: `Risk Identification`

## 3. Risk assessment

Risk score = likelihood × impact.

- Likelihood: 1 (rare) to 5 (almost certain)
- Impact: 1 (low) to 5 (severe)

| Level | Score |
|---|---|
| Critical | 20-25 |
| High | 15-19 |
| Medium | 7-14 |
| Low | 1-6 |

| Risk | Likelihood | Impact | Score | Level |
|---|---:|---:|---:|---|
| R1 | 4 | 5 | 20 | Critical |
| R2 | 4 | 4 | 16 | High |
| R3 | 3 | 5 | 15 | High |
| R4 | 3 | 4 | 12 | Medium |
| R5 | 2 | 5 | 10 | Medium |
| R6 | 3 | 3 | 9 | Medium |
| R7 | 2 | 3 | 6 | Low |

In the workbook the score is a formula and conditional formatting colors it by the bands above. The level is picked
from a dropdown, so it has to be updated by hand if a score changes.

Workbook sheet: `Risk Assessment`

## 4. Risk treatment plan

| Risk | Mitigation | NIST SP 800-53 Rev. 5 | Owner | Status |
|---|---|---|---|---|
| R1 | Offline and cloud backups; EDR | CP-9, SI-3 | IT Director | In Progress |
| R2 | MFA; phishing simulations | IA-2, AT-2 | IT Sec Lead | Planned |
| R3 | Full-disk encryption; remote wipe | SC-28(1), AC-19(5), MP-6(8) * | IT Director | Complete |
| R4 | Least privilege; access reviews | AC-2, AC-6 * | Ops Manager | In Progress |
| R5 | Strong password policy; lockout | IA-5, AC-7 * | Net Admin | Planned |
| R6 | Improve HR permissions | AC-6 | HR Manager | Planned |
| R7 | Redundancy and failover | CP-10 | Infra Lead | In Progress |

\* Differs from the workbook, which lists MP-5 for R3, AC-2 for R4 and IA-5 for R5. MP-5 is Media Transport; disk
encryption on a laptop is protection of information at rest. AC-6 and AC-7 cover the least privilege and lockout parts
of R4 and R5.

What the controls are:

| Control | Title |
|---|---|
| AC-2 | Account Management |
| AC-6 | Least Privilege |
| AC-7 | Unsuccessful Logon Attempts |
| AC-19(5) | Access Control for Mobile Devices: Full Device or Container-based Encryption |
| AT-2 | Literacy Training and Awareness |
| CP-9 | System Backup |
| CP-10 | System Recovery and Reconstitution |
| IA-2 | Identification and Authentication (Organizational Users); MFA is IA-2(1) and IA-2(2) |
| IA-5 | Authenticator Management |
| MP-6(8) | Media Sanitization: Remote Purging or Wiping of Information |
| SC-28(1) | Protection of Information at Rest: Cryptographic Protection |
| SI-3 | Malicious Code Protection |

Workbook sheet: `Risk Treatment Plan`

## 5. Executive summary

The three highest risks:

1. Ransomware against client case files (R1, Critical)
2. Phishing through email (R2, High)
3. Device theft exposing client data (R3, High)

Recommended actions:

- Enforce MFA firm-wide
- Deploy EDR and encryption
- Establish an offline backup strategy
- Run quarterly access reviews
- Strengthen password and VPN security
- Improve system redundancy

Workbook sheet: `Executive Summary`

## 6. Risk heatmap

![Risk heatmap: likelihood against impact, R1 to R7](Risk_Heatmap.png)

To redraw it (Python 3):

```bash
pip install matplotlib numpy
python heatmap.py
```

This writes `Risk_Heatmap.png` to the current folder. The likelihood and impact values are typed into the script, not
read from the workbook, so change both together. The same values are in the `Heatmap Data` sheet.

## Files

| File | Description |
|---|---|
| `Risk Register Project.xlsx` | Risk register with score formulas, dropdowns and conditional formatting |
| `Risk Register Project.docx` | Written summary with screenshots of each sheet |
| `heatmap.py` | Draws the heatmap |
| `Risk_Heatmap.png` | The heatmap |

## Limitations

- The firm is fictional, so the scores are judgment calls, not based on incident data or interviews.
- Scores are before treatment. There is no residual risk score, even for R3, which is marked Complete.
- One risk per asset; a real register would be longer and include due dates and risk acceptance.

## Skills practiced

Qualitative risk scoring, control mapping, GRC documentation, Excel formulas and validation, plotting with Python.

This is part of my personal GRC and cybersecurity portfolio. If you'd like to review or collaborate on GRC or
cybersecurity projects, feel free to connect.

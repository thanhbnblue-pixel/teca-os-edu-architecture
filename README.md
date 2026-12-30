# Teca OS EDU — Public Reference Architecture

> **Clean, privacy-first reference architecture for vocational and higher education institutions in Vietnam.**  
> Live interactive demos: **[teca.ai.vn/trainghiem?mode=edu](https://teca.ai.vn/trainghiem?mode=edu)** · Security model: **[teca.ai.vn/security](https://teca.ai.vn/security)** · Cost estimator: **[teca.ai.vn/du-toan](https://teca.ai.vn/du-toan)**

---

## 1. Purpose of This Repository

This repository publishes **only** the public architectural blueprint, security principles, and compliance alignment notes behind **Teca OS EDU**.  
It contains **no production credentials, no private source code, and no customer or learner data**.

## 2. High-Level 6-Domain Architecture

```mermaid
flowchart LR
    CRM["1. Admissions & CRM\n(UTM, 0% PII)"] --> LMS["2. Training & LMS\n(Classes, Attendance, Grades)"]
    LMS --> COMP["3. Diploma & Compliance\n(TT 10/2026 · KH 2355)"]
    LMS --> FIN["4. Tuition & Social Insurance\n(ND 374/2025)"]
    COMP --> APPR["5. 4-Level Approval Gate\n(Human-in-the-Loop)"]
    FIN --> APPR
    APPR --> SEC["6. Privacy & Archiving\n(Law 91/2025 · 3-Tier Backup)"]
```

## 3. Core Engineering Principles

1. **RAM-Only, Zero-Retention Validation:** Uploaded Excel files for compliance preview are parsed strictly in memory and discarded immediately after returning anonymized results.
2. **PII Masking by Default (`Law 91/2025/QH15`):** Sensitive identifiers (such as citizen ID numbers) are masked in previews and telemetry outputs (e.g., `0010****89`).
3. **RBAC `Deny-by-Default`:** Every route explicitly declares allowed roles across academic, admissions, finance, and leadership layers; unknown requests are denied by default.
4. **AI With Brakes (Human-in-the-Loop):** AI handles repetitive drafting and structured extraction, while deterministic Python handles calculations and compliance rules. **AI never auto-approves official decisions.**
5. **3-Tier Archiving & Verified Recovery (`ND 85/2016`):** Hot/Warm/Cold storage separation paired with `3-2-1` backup verification using SHA-256 checksums.

## 4. Compliance References

- **Circular 10/2026/TT-BGDĐT:** Digital diploma and training record standards.
- **Plan 2355/KH-BGDĐT:** Digitization of historical student record books.
- **Decree 374/2025:** Tuition and social-insurance coordination workflows.
- **Law 91/2025/QH15:** Personal data protection and minimization.
- **Decree 85/2016:** Information system security grading.

---

## Author

**Bùi Ngọc Thành** — Educational Digital Architecture & Creator of Teca OS EDU  
Notes & Hub: **[teca.ai.vn/thanh](https://teca.ai.vn/thanh)** · GitHub: **[@thanhbnblue-pixel](https://github.com/thanhbnblue-pixel)**

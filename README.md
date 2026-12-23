# OWASP Juice Shop — Web Application Vulnerability Assessment

> CyberSNova Cyber Security Internship — Intermediate Level  
> Project: OWASP Juice Shop Security Assessment  
> Assessment Type: Manual Web Application Vulnerability Assessment

## Overview

This repository contains the practical evidence for a manual security assessment of the intentionally vulnerable **OWASP Juice Shop** training application.

The assessment validated **five distinct vulnerabilities** using Burp Suite Community Edition and Firefox. The evidence package contains **27 screenshots** covering baseline behavior, request manipulation, responses, application impact, and challenge completion.

The assessment was performed against a local training instance at:

```text
http://127.0.0.1:3000
```

No production system was assessed.

## Findings Summary

| ID | Vulnerability | Severity | Primary Impact |
|---|---|---|---|
| VULN-01 | Sensitive Data Exposure — Password Hash Disclosure via REST API | High | Exposure of authentication material |
| VULN-02 | Broken Access Control / IDOR — Unauthorized Basket Access | High | Unauthorized access to another user's basket |
| VULN-03 | SQL Injection — Authentication Bypass | Critical | Administrator authentication / account compromise |
| VULN-04 | DOM-Based Cross-Site Scripting | Medium | Client-side script execution |
| VULN-05 | Business Logic Flaw — Negative Quantity Manipulation | High | Transaction manipulation / unauthorized financial impact |

The report identifies one Critical, three High, and one Medium finding, with SQL injection requiring immediate remediation. 

## Assessment Methodology

```text
Application Mapping
        ↓
Request Interception
        ↓
Baseline Establishment
        ↓
Input / Authorization Manipulation
        ↓
Impact Validation
        ↓
Evidence Collection
        ↓
Risk Assessment
        ↓
Remediation Recommendations
```

Testing focused on:

- Web application functionality
- REST API behavior
- Authentication
- Authorization
- Input handling
- Client-side security
- Business-rule enforcement

## Tools

- Burp Suite Community Edition
- Firefox
- OWASP Juice Shop
- Browser Developer Tools

## Evidence Structure

```text
OWASP-Juice-Shop-Security-Assessment/
│
├── README.md
│
├── Vulnerability-1/
│   ├── VULN-01-01-challenge-metadata.png
│   ├── VULN-01-02-unauthenticated-whoami.png
│   ├── VULN-01-03-authenticated-whoami.png
│   ├── VULN-01-04-whoami-field-email.png
│   ├── VULN-01-05-password-hash-exposed.png
│   └── VULN-01-06-challenge-solved.png
│
├── Vulnerability-2/
│   ├── VULN-02-00-own-basket-request.png
│   ├── VULN-02-01-USER-B-ID-07.png
│   ├── VULN-02-02-USER-A-ID-06.png
│   ├── VULN-02-03-USER-B-ID-07-authenticated_by_USER-A_JWT-token.png
│   └── VULN-02-04-challenge-solved.png
│
├── Vulnerability-3/
│   ├── VULN-03-00-search-baseline.png
│   ├── VULN-03-01-Normal-Login.png
│   ├── VULN-03-02-SQLi-Authentication-Bypass.png
│   └── VULN-03-03-challenge-solved.png
│
├── Vulnerability-4/
│   ├── VULN-04-00-Admin-Config-Access.png
│   ├── VULN-04-00-payload-entered.png
│   ├── VULN-04-01-payload-executed.png
│   └── VULN-04-02-challenge-solved.png
│
└── Vulnerability-5/
    ├── VULN-05-00-basketitem-request.png
    ├── VULN-05-01-add-product-basketitem-request.png
    ├── VULN-05-02-add-product-basketitem-repeater-response.png
    ├── VULN-05-03-add-product-basketitem-repeater-change-quantity-response.png
    ├── VULN-05-04-add-product-basketitem-repeater-change-quantity to -huge-number-response.png
    ├── VULN-05-05-negative-quantity-basket.png
    ├── VULN-05-06-financial-impact.png
    └── VULN-05-07-payback-time-solved.png
```

### Evidence Count

| Finding | Evidence in archive |
|---|---:|
| VULN-01 | 6 |
| VULN-02 | 5 |
| VULN-03 | 4 |
| VULN-04 | 4 total (3 finding evidence + 1 contextual screenshot) |
| VULN-05 | 8 |
| **Total** | **27** |

The supplied report's evidence register maps the primary finding evidence to the corresponding screenshots. The additional `VULN-04-00-Admin-Config-Access.png` is retained as contextual evidence from the supplied archive.

## Finding Details

### VULN-01 — Password Hash Disclosure

**Severity:** High  
**Endpoint:** `GET /rest/user/whoami?fields=password`  
**CWE:** CWE-200

The assessment demonstrated that a client-controlled field selection could cause the authenticated user endpoint to return a password hash.

**Impact:** Exposure of password hashes creates authentication material that could be subjected to offline cracking.

**Recommended remediation:**

- Return only approved user-facing fields.
- Enforce server-side response-field allowlists.
- Never serialize password hashes into normal API responses.
- Use strong password hashing such as Argon2id, scrypt, or bcrypt.
- Add regression tests for sensitive-field exposure.

### VULN-02 — Broken Access Control / IDOR

**Severity:** High  
**Endpoint:** `GET /rest/basket/<basket-id>`  
**CWE:** CWE-639

The assessment demonstrated that changing a basket identifier could allow one authenticated user context to retrieve another user's basket.

**Impact:** Unauthorized access to another user's basket data and violation of user isolation.

**Recommended remediation:**

- Enforce server-side object ownership checks.
- Compare authenticated identity with resource ownership.
- Centralize object-level authorization.
- Never rely on object IDs as a security control.
- Add cross-user authorization tests.

### VULN-03 — SQL Injection Authentication Bypass

**Severity:** Critical  
**Endpoint:** `POST /rest/user/login`  
**CWE:** CWE-89

The assessment demonstrated SQL injection in the login flow, resulting in successful administrator authentication.

**Impact:** Authentication bypass and potential administrator-level account compromise.

**Recommended remediation:**

- Use parameterized queries / prepared statements.
- Never concatenate user-controlled input into SQL.
- Apply server-side validation as a secondary control.
- Use least-privileged database accounts.
- Add SQL-injection regression tests.

### VULN-04 — DOM-Based Cross-Site Scripting

**Severity:** Medium  
**Location:** Search route / `#/search?q=<payload>`  
**CWE:** CWE-79

The assessment demonstrated client-side script execution through attacker-controlled search input.

**Impact:** JavaScript execution in the application's origin, potentially enabling client-side attacks depending on application controls.

**Recommended remediation:**

- Avoid unsafe DOM sinks such as `innerHTML` for untrusted data.
- Prefer safe DOM APIs such as `textContent`.
- Apply context-appropriate output encoding/sanitization.
- Use CSP as defense in depth.
- Add DOM XSS security tests.

### VULN-05 — Negative Quantity Business Logic Flaw

**Severity:** High  
**Endpoint:** `PUT /api/BasketItems/<basket-item-id>`  
**CWE:** CWE-20

The assessment demonstrated that a negative quantity could be accepted by the BasketItems API, resulting in a negative basket/order value.

**Demonstrated impact:** A quantity of `-100` for a `$1.99` product produced a `-$199.00` basket/order value in the training environment.

**Recommended remediation:**

- Enforce positive quantity limits server-side.
- Validate business rules before updating basket state.
- Reject negative, zero, excessively large, and malformed quantities.
- Recalculate totals server-side.
- Add transaction and business-rule regression tests.

## Risk Summary

| Severity | Count | Findings |
|---|---:|---|
| Critical | 1 | VULN-03 |
| High | 3 | VULN-01, VULN-02, VULN-05 |
| Medium | 1 | VULN-04 |

### Remediation Priority

1. Eliminate SQL injection from the login endpoint.
2. Implement server-side object-level authorization for basket resources.
3. Enforce transaction quantity and business-rule validation.
4. Remove password hashes from user-facing API responses.
5. Correct unsafe DOM handling in the search functionality.

## Security Notes

This repository is intended for authorized cybersecurity education and training.

The original assessment report states that session tokens and other dynamic values visible in evidence are laboratory artifacts and should be **redacted before external distribution**.

**Before making this repository public:**

- Review every screenshot for bearer tokens/session cookies.
- Redact dynamic authentication tokens.
- Remove personal-looking test data where necessary.
- Do not upload credentials, secrets, or reusable tokens.
- Keep the original unmodified evidence archive separately.

## Final Report

A 28-page professional vulnerability assessment report was produced for this project. It includes:

- Problem statement
- Scope and objectives
- Assessment methodology
- Five vulnerability findings
- Technical validation
- Impact analysis
- Remediation recommendations
- Overall risk assessment
- Evidence register
- References
- Submission checklist

**Recommended GitHub location after redaction:**

```text
00-Final-Report/
└── OWASP-Juice-Shop-Vulnerability-Assessment-Report.pdf
```

Do not upload the currently supplied PDF unchanged to a public repository until its screenshots have been reviewed and sensitive dynamic values have been redacted.

## Assessment Limitations

- Testing was performed against an intentionally vulnerable training application.
- Source-code review was not performed.
- No denial-of-service or destructive testing was required.
- The exact Juice Shop version was not independently recorded in the collected evidence.

## References

The assessment report references:

- OWASP Top 10
- OWASP Juice Shop Companion Guide
- MITRE CWE-20
- MITRE CWE-79
- MITRE CWE-89
- MITRE CWE-200
- MITRE CWE-639

## Author

**Yashdeep Sankhla**  
Cyber Security Intern — CyberSNova

GitHub: `y4shsec`

---

> **Disclaimer:** All testing documented here was performed against an intentionally vulnerable training environment for authorized educational purposes. Do not apply these techniques to systems without explicit authorization.

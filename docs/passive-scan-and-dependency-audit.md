# Passive Security Scan and Dependency Audit – Summary

**Area:** Task 4 – Defensive security
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document summarises the OWASP ZAP passive scan and the dependency audit of the CARE backend and frontend.

---

## 1. Passive Scan – OWASP ZAP 2.17.0

### Setup

| Item | Detail |
|------|--------|
| **Mode** | Proxy, **passive only**: 62 passive rules, no spider, no active attacks |
| **Traffic** | The normal browser tests ran through ZAP while using both workflows |
| **Messages captured** | 9,252 |
| **Triage** | Every alert sorted into genuine, development-only, or false positive |

### Alerts and Conclusions

| Alert | Conclusion | Finding |
|-------|------------|---------|
| Cross-domain misconfiguration (CORS `*`) | Genuine, but local settings only; production uses an allow-list | F-04 |
| CSP header not set | Vite dev server sends none; production nginx sends CSP only in Report-Only mode, which blocks nothing | F-02 |
| Server version leak (Werkzeug/Python) | Local development server only | F-06 |
| Missing anti-clickjacking / nosniff on frontend | Development artefact; production nginx sets both | — |
| "Sensitive information in URL" (`?token=`) | **False positive:** Vite's hot-reload token, not a CARE login token | — |
| Private IP and timestamp disclosure | **False positives:** a code comment and numeric constants in libraries | — |

---

## 2. Dependency Audit

| Tool | Scope | Result |
|------|-------|--------|
| **pip-audit** | All 194 installed backend packages | 186 clean; key packages have advisories |
| **npm audit** | Frontend | 9 advisories, all in build tools (dev dependencies) that do not ship to users |

### Backend Packages With Advisories

Django 6.0, Django REST Framework 3.16.1 and PyJWT 2.12.0 sit on the request path of **both workflows** and have published advisories: **119 unique in total, 7 Critical**.

### Why They Were Not Upgraded

Changing application dependencies needs the team's approval, so the packages were not upgraded as part of testing. The fixed versions are listed in `testing/security/SECTION4-REPORT.md`. This is tracked as defect **DEF-14**, one of the two open priority-1 defects behind the **HOLD** release decision.

---

## 3. Related Files

| What | Where |
|------|-------|
| Full security report, including fixed versions | `testing/security/SECTION4-REPORT.md` |
| Security test suite | `testing/security/` |

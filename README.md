# skill-security-audit

> OWASP Top 10 security audit for web applications and APIs. Finds vulnerabilities, generates remediation reports, and checks LGPD compliance — in minutes.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://github.com/anthropics/skills)
[![OWASP](https://img.shields.io/badge/OWASP-Top%2010%202021-red)](https://owasp.org/Top10/)
[![Author](https://img.shields.io/badge/Author-Vinicius%20Maurente-6366f1)](https://github.com/viniciusmaurente)

---

## What it does

A systematic security audit skill that analyzes your codebase and infrastructure against industry standards:

| Coverage | Details |
|---|---|
| **OWASP Top 10 (2021)** | All 10 categories, 50+ checks |
| **Authentication** | JWT, session, bcrypt, MFA |
| **Injection** | SQL, NoSQL, command, template, XPath |
| **Secrets scanning** | API keys, .env, hardcoded credentials |
| **Infrastructure** | Headers, TLS, CORS, Nginx config |
| **Dependencies** | npm audit, pip-audit, known CVEs |
| **LGPD Compliance** | Brazilian data protection requirements |

## Installation

```bash
# Via Claude Code
claude skill install viniciusmaurente/skill-security-audit

# Or clone directly
git clone https://github.com/viniciusmaurente/skill-security-audit
```

## Usage

```
"Audit my application for security vulnerabilities"
"Check my API for OWASP Top 10 issues"
"Review my authentication implementation"
"Scan this codebase for hardcoded secrets"
"Check LGPD compliance for my SaaS"
"Pre-deployment security review"
```

## Sample Report Output

```
SECURITY AUDIT REPORT
═════════════════════════════════════════════════
Application: my-saas-api
Date: 2026-03-29
Risk Level: HIGH

SUMMARY
  ✗ Critical:  0
  ✗ High:      2
  ⚠ Medium:    4
  ℹ Low:       3
  ✓ Pass:      6 categories

══════════════════════════════════════════════════
FINDINGS
══════════════════════════════════════════════════

[SEC-001] HIGH | A02 Cryptographic Failure
Location: src/services/user.service.ts:47
Issue: Password hashed with bcrypt cost factor 8 (minimum required: 12)

Current code:
  const hash = await bcrypt.hash(password, 8)  // ❌ Too low

Fix:
  const hash = await bcrypt.hash(password, 12)  // ✅

Impact: Faster brute-force attacks on compromised database
Reference: CWE-916, OWASP A02

──────────────────────────────────────────────────

[SEC-002] HIGH | A05 Security Misconfiguration
Location: src/app.ts:23
Issue: CORS allows all origins in production

Current code:
  app.use(cors())  // ❌ Wildcard

Fix:
  app.use(cors({
    origin: ['https://yourdomain.com', 'https://www.yourdomain.com'],
    credentials: true,
  }))  // ✅

Impact: Cross-origin requests from any domain
Reference: OWASP A05

──────────────────────────────────────────────────

[SEC-003] MEDIUM | A07 Auth Failure
Location: src/middleware/auth.ts:15
Issue: JWT refresh token not rotated on use

Fix: Implement refresh token rotation with Redis blocklist
[... code example provided ...]

══════════════════════════════════════════════════
REMEDIATION CHECKLIST
══════════════════════════════════════════════════

Priority 1 — Fix before deploy (High):
  □ Increase bcrypt cost factor to 12 (SEC-001)
  □ Restrict CORS to specific origins (SEC-002)

Priority 2 — Fix within 30 days (Medium):
  □ Implement JWT refresh token rotation (SEC-003)
  □ Add rate limiting to /api/auth/* (SEC-004)
  □ Enable HSTS header (SEC-005)
  □ Add Content-Security-Policy header (SEC-006)

PASSED CATEGORIES
  ✓ A01 Broken Access Control — No IDOR vulnerabilities found
  ✓ A03 Injection — Parameterized queries used correctly
  ✓ A08 Data Integrity — No unsafe deserialization
  ✓ A10 SSRF — No server-side URL fetching identified
```

## Audit Categories

### OWASP Top 10 (2021)

| # | Category | Checks |
|---|---|---|
| A01 | Broken Access Control | IDOR, privilege escalation, JWT validation |
| A02 | Cryptographic Failures | Password hashing, TLS, encryption at rest |
| A03 | Injection | SQL, NoSQL, command, template injection |
| A04 | Insecure Design | Rate limiting, business logic, account lockout |
| A05 | Security Misconfiguration | Headers, CORS, debug mode, defaults |
| A06 | Vulnerable Components | npm audit, known CVEs, outdated packages |
| A07 | Auth Failures | Session management, MFA, credential exposure |
| A08 | Data Integrity | Deserialization, CI/CD security |
| A09 | Logging Failures | Audit logs, alerting, PII in logs |
| A10 | SSRF | URL validation, allowlists |

### Additional Checks

- **Secrets scanning** — 15+ patterns (AWS keys, Stripe, GitHub tokens, etc.)
- **LGPD** — 8 compliance requirements for Brazilian applications
- **Security headers** — HSTS, CSP, X-Frame-Options, X-Content-Type-Options
- **Docker** — Image scanning, non-root user, exposed ports

## Severity Levels

| Level | Meaning | Response Time |
|---|---|---|
| 🔴 **CRITICAL** | Immediate system compromise possible | Fix now |
| 🟠 **HIGH** | Significant risk, likely exploitable | Fix before deploy |
| 🟡 **MEDIUM** | Moderate risk, conditional exploit | 30 days |
| 🔵 **LOW** | Minor issue, defense in depth | 90 days |
| ⚪ **INFO** | Best practice recommendation | As prioritized |

## Context

This skill was developed in the context of professional software engineering education at [Imersão Vinicius Maurente](https://github.com/viniciusmaurente), covering security auditing as part of the end-to-end software delivery curriculum.

## Author

**Vinicius Maurente**
Mestre e Doutorando em Engenharia da Computação — Especialista em IA

- GitHub: [@viniciusmaurente](https://github.com/viniciusmaurente)
- YouTube: [@Vinicius.Maurente](https://www.youtube.com/@Vinicius.Maurente/shorts)

## License

MIT — free to use in commercial and personal projects.

---

> **Disclaimer:** This skill performs static analysis and pattern matching. It does not replace a full penetration test by a certified security professional. Critical systems should also undergo manual security assessment.

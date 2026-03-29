---
name: security-audit
version: 1.0.0
description: >
  Automated security audit skill based on OWASP Top 10, CWE/SANS, and LGPD compliance.
  Analyzes codebases for vulnerabilities including SQL injection, XSS, CSRF,
  broken authentication, insecure configurations, and exposed secrets.
  Generates actionable remediation reports with severity classifications.
author: Vinicius Maurente <https://github.com/viniciusmaurente>
license: MIT
tags:
  - security
  - owasp
  - audit
  - penetration-testing
  - vulnerability-scanning
  - lgpd
  - compliance
compatibility:
  - claude-code
  - cursor
  - github-copilot
---

# Security Audit Skill

## What this skill does

Performs a comprehensive security review of web applications, APIs, and infrastructure configurations, covering:

- **OWASP Top 10 (2021)** — Complete vulnerability checklist
- **Authentication & Authorization** — JWT, session management, RBAC
- **Input validation** — SQL injection, XSS, command injection, path traversal
- **Secrets & credentials** — Exposed keys, hardcoded passwords, .env exposure
- **Infrastructure** — Server configuration, headers, TLS/SSL, firewall
- **LGPD compliance** — Brazilian data protection law requirements
- **Dependency vulnerabilities** — Known CVEs in npm/pip/composer packages

## When to use this skill

Trigger this skill when the user asks to:
- Audit code for security vulnerabilities
- Perform a pre-deployment security review
- Check OWASP compliance
- Review authentication implementation
- Scan for hardcoded secrets or credentials
- Check LGPD/GDPR data protection compliance
- Review API security
- Assess infrastructure security posture

## Skill Instructions

### Audit Methodology

When performing a security audit, follow this structured approach:

**Step 1 — Reconnaissance**
- Identify technology stack, frameworks, and versions
- Map all API endpoints and authentication flows
- Identify data storage and processing points
- Note external integrations and third-party services

**Step 2 — Vulnerability Analysis**
For each category below, check and report:

#### A01 — Broken Access Control
- [ ] Horizontal privilege escalation (user A accessing user B's data)
- [ ] Vertical privilege escalation (user accessing admin endpoints)
- [ ] Insecure direct object references (IDOR)
- [ ] Missing authorization middleware on protected routes
- [ ] JWT not validated server-side

#### A02 — Cryptographic Failures
- [ ] Passwords stored as plain text or with weak hashing (MD5, SHA1)
- [ ] bcrypt cost factor < 12
- [ ] Sensitive data transmitted over HTTP
- [ ] Weak JWT secrets (less than 256 bits)
- [ ] TLS version below 1.2
- [ ] PII stored unencrypted at rest

#### A03 — Injection
- [ ] SQL injection (raw queries with user input)
- [ ] NoSQL injection
- [ ] Command injection (exec, spawn with user input)
- [ ] LDAP injection
- [ ] XPath injection
- [ ] Template injection (SSTI)

#### A04 — Insecure Design
- [ ] Missing rate limiting on auth endpoints
- [ ] No account lockout after failed attempts
- [ ] Predictable resource identifiers (sequential IDs)
- [ ] Business logic flaws (price manipulation, quantity bypass)

#### A05 — Security Misconfiguration
- [ ] Default credentials not changed
- [ ] Verbose error messages in production
- [ ] Debug mode enabled in production
- [ ] Unnecessary features/endpoints enabled
- [ ] Missing security headers
- [ ] CORS wildcard (*) in production

#### A06 — Vulnerable and Outdated Components
- [ ] npm audit / pip-audit findings
- [ ] Outdated Docker base images
- [ ] Known CVEs in direct dependencies
- [ ] Dependencies with no security updates in 2+ years

#### A07 — Identification and Authentication Failures
- [ ] Weak password policy
- [ ] Missing MFA on admin accounts
- [ ] Session not invalidated on logout
- [ ] JWT refresh token not rotated
- [ ] Credentials exposed in logs or URLs

#### A08 — Software and Data Integrity Failures
- [ ] No integrity verification on downloaded resources
- [ ] Unsafe deserialization
- [ ] CI/CD pipeline not secured
- [ ] Auto-update without signature verification

#### A09 — Security Logging and Monitoring Failures
- [ ] Failed login attempts not logged
- [ ] No alerting on suspicious activity
- [ ] Logs contain PII or credentials
- [ ] Log injection vulnerability

#### A10 — Server-Side Request Forgery (SSRF)
- [ ] User-controlled URLs fetched server-side
- [ ] No allowlist for outbound requests
- [ ] Cloud metadata endpoints accessible

#### Secrets & Credentials
- [ ] API keys in source code
- [ ] .env files committed to repository
- [ ] Credentials in Docker images
- [ ] Tokens in client-side JavaScript

#### LGPD Compliance (Brazilian Data Protection)
- [ ] Privacy policy present and accessible
- [ ] Explicit consent for data collection
- [ ] Right to deletion implemented
- [ ] Data minimization (collecting only necessary data)
- [ ] Data breach notification procedure (72h to ANPD)
- [ ] DPO (Data Protection Officer) identified
- [ ] Data retention policy defined

**Step 3 — Report Generation**

Generate a structured report with:

```
SECURITY AUDIT REPORT
=====================
Application: [name]
Date: [date]
Auditor: Powered by skill-security-audit (viniciusmaurente)

EXECUTIVE SUMMARY
  Risk Level: CRITICAL / HIGH / MEDIUM / LOW
  Critical findings: X
  High findings: X
  Medium findings: X
  Low findings: X

FINDINGS
  [ID] SEVERITY: [CRITICAL/HIGH/MEDIUM/LOW/INFO]
  Category: [OWASP category]
  Location: [file:line or endpoint]
  Description: [what the vulnerability is]
  Impact: [what an attacker could do]
  Evidence: [code snippet or config]
  Remediation: [exact fix with code example]
  References: [CWE, CVE, OWASP link]

REMEDIATION CHECKLIST
  Priority 1 — Fix immediately (Critical):
    □ [item]
  Priority 2 — Fix before deploy (High):
    □ [item]
  Priority 3 — Fix within 30 days (Medium):
    □ [item]
```

### Severity Classification

| Severity | Criteria | SLA |
|---|---|---|
| CRITICAL | Remote code execution, authentication bypass, data breach | Fix immediately |
| HIGH | Privilege escalation, SQL injection, exposed secrets | Fix before deploy |
| MEDIUM | CSRF, XSS, information disclosure | Fix within 30 days |
| LOW | Missing headers, verbose errors, minor issues | Fix within 90 days |
| INFO | Best practice recommendations | As prioritized |

### Output Rules
- Always provide the exact code fix, not just the description
- Group findings by severity (Critical first)
- Include OWASP reference number for each finding
- Mark "PASS" for categories with no issues found
- Never suggest security through obscurity as a fix
- Always recommend defense in depth

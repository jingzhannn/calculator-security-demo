# Security Scanning

## Overview
This repository uses three types of security scanning:

### SAST (Static Analysis with CodeQL)
- Scans source code for vulnerabilities
- Runs on push to main branch
- Checks for: 
  - SQL injection, command injection, path traversal
  - Hardcoded secrets and credentials
  - Insecure cryptography (MD5, SHA1)
  - Dangerous functions (eval, exec, pickle)
  - Missing input validation and CSRF protection
  - Tainted data flow vulnerabilities
- Artifacts: See GitHub Security tab

### SCA (Dependency Check)
- Scans Python packages for known CVEs
- Runs on push to main branch
- Checks for:
  - Outdated packages (e.g., Werkzeug 2.0.1)
  - Known CVEs in Flask, Jinja2, MarkupSafe
  - Vulnerable transitive dependencies
  - Available security patches
  - License compliance issues
- Artifacts: sca-reports

### DAST (Live Application with ZAP)
- Tests running application for vulnerabilities
- Runs on push to main branch
- Checks for:
  - Missing security headers (CSP, X-Frame-Options, HSTS)
  - HTTP-only sites without HTTPS/TLS
  - Server version information disclosure
  - Cross-site scripting (XSS) vulnerabilities
  - Clickjacking risks
  - Insufficient cross-origin isolation
  - API endpoint vulnerabilities
- Artifacts: zap-baseline-reports, zap-fullscan-reports
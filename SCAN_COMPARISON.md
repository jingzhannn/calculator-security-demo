# Scanner Comparison

## Only CodeQL (SAST) Found
- Hardcoded secrets and credentials in source code
- SQL injection, command injection, path traversal vulnerabilities
- Insecure use of eval(), exec(), pickle functions
- Weak cryptography (MD5, SHA1) and insecure random generation
- Missing input validation and CSRF protection
- Tainted data flow from user input to sensitive operations
- Debug mode enabled in production code

## Only ZAP (DAST) Found
- Missing Content-Security-Policy header (Alert 10038)
- HTTP-only site without HTTPS/TLS encryption (Alert 10106)
- Missing X-Frame-Options causing clickjacking risk (Alert 10020)
- Missing X-Content-Type-Options header (Alert 10021)
- Missing Permissions-Policy header (Alert 10063)
- Strict-Transport-Security header not set (Alert 10035)
- Server version information disclosure - Werkzeug/2.0.1 Python/3.9.25 (Alert 10036)
- Insufficient site isolation against Spectre attacks (Alert 90004)
- Timestamp disclosure in responses (Alert 10096)

## Only Dependency-Check (SCA) Found
- Werkzeug 2.0.1 outdated (current version 3.1.x, 3+ years old)
- Known CVEs in Flask framework and dependencies
- Vulnerable versions of Jinja2, MarkupSafe packages
- Security patches available for installed packages
- Transitive dependency vulnerabilities
- License compliance issues

## All Three Tools
- XSS vulnerabilities (SAST: unsanitized templates, DAST: payload testing, SCA: template engine CVEs)
- Known framework vulnerabilities (different detection methods)
- None detected in current calculator app scans
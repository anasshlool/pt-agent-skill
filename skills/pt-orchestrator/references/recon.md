# Reconnaissance Procedures

Run these procedures to build a complete Target Profile before vulnerability testing.

## 1. HTTP Headers & Technology Detection

```bash
# Headers -- server, framework, cookies, security headers
curl -sI <target>

# Full technology fingerprint
whatweb <target>

# WAF detection
wafw00f <target>
```

Look for:
- `Server` header (Apache, Nginx, IIS)
- `X-Powered-By` (PHP, ASP.NET, Express)
- `Set-Cookie` (session mechanism: `csrftoken` = Django, `PHPSESSID` = PHP)
- Security headers: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-XSS-Protection`
- Missing security headers = potential CSRF, XSS vectors

## 2. Technology Vulnerability Lookup

After identifying technologies, versions, CMS platforms, frameworks, or solutions from Step 1 (or any later step), **immediately search for known vulnerabilities** for each detected component.

For every identified technology + version (e.g., Apache 2.4.49, PHP 8.1, WordPress 6.2, Jira 9.4, Laravel 10, Drupal 10.1):

```
WebSearch: "[technology] [version] CVE exploit vulnerability"
WebSearch: "[technology] [version] security advisory"
```

Also check for:
- Default credentials for the detected CMS/solution
- Known misconfigurations specific to that technology
- End-of-life / unsupported versions with unpatched vulns
- Recently disclosed (last 12 months) CVEs for that stack

Record findings in this format:
```
## Vulnerability Lookup Results
| Technology | Version | CVE / Advisory | Severity | Description |
|---|---|---|---|---|
| Apache | 2.4.49 | CVE-2021-41773 | Critical | Path traversal + RCE |
| WordPress | 6.2 | None found | - | - |
```

**If a critical or high-severity CVE is found, flag it for immediate testing in Phase 2.**

## 3. DNS & Infrastructure

```bash
# DNS records
dig <domain> ANY
dig <domain> TXT

# Zone transfer attempt
dig axfr @<nameserver> <domain>
```


## 4. Port Scanning

```bash
# Quick service detection
nmap -sV -sC -T4 <target>

# Top 1000 ports
nmap -sV --top-ports 1000 -T4 <target>

# Full scan (if scope allows)
nmap -sV -p- -T4 <target>
```

## 5. Directory & Endpoint Discovery

```bash
# ffuf -- fast fuzzing
ffuf -u <target>/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,301,302,403 -t 50

# With extensions
ffuf -u <target>/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.asp,.aspx,.jsp,.html,.js,.json,.xml,.txt,.bak,.old -mc 200,301,302,403

# Recursive
ffuf -u <target>/FUZZ -w /usr/share/wordlists/dirb/common.txt -mc 200,301,302,403 -recursion -recursion-depth 2
```

Common wordlists:
- `/usr/share/wordlists/dirb/common.txt` -- general
- `/usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` -- comprehensive
- `/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt`
- `/usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt` -- API specific

## 6. API Discovery

```bash
# Check common API paths
for path in /api /api/v1 /api/v2 /swagger /swagger.json /swagger/v1/swagger.json /openapi.json /api-docs /graphql /graphiql /_api /rest; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "<target>$path")
  echo "$path -> $code"
done

# GraphQL introspection
curl -s -X POST <target>/graphql -H "Content-Type: application/json" -d '{"query":"{__schema{types{name}}}"}'
```

Test RESTful patterns when API found:
- `/api/v1/users/<id>`, `/api/v1/users/me`, `/api/v1/users?role=admin`
- `/api/v2/users` (version bump), `/api/internal/users` (internal API)

## 7. JavaScript Analysis

```bash
# Find JS files
katana -u <target> -d 2 -jc -silent | grep "\.js$" | sort -u

# Extract endpoints from JS
curl -s <target>/path/to/app.js | grep -oP '["'"'"'](/[a-zA-Z0-9_/\-\.]+)["'"'"']' | sort -u

# Look for secrets in JS
curl -s <target>/path/to/app.js | grep -iE '(api[_-]?key|secret|token|password|auth|bearer)'

# Check for source maps
curl -sI <target>/path/to/app.js | grep -i sourcemap
```

## 8. Authentication Flow Mapping

Check for and document these endpoints:
- **Login**: `/login`, `/signin`, `/auth/login`, `/api/auth/login`
- **Register**: `/register`, `/signup`, `/api/auth/register`
- **Password Reset**: `/forgot-password`, `/reset-password`, `/api/auth/reset`
- **2FA**: `/2fa`, `/mfa`, `/verify`, `/otp`
- **OAuth**: `/oauth/authorize`, `/auth/callback`, `/login/oauth`
- **Profile**: `/profile`, `/account`, `/me`, `/api/users/me`

```bash
# Submit login and analyze auth mechanism
curl -sv -X POST <target>/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=test&password=test" 2>&1
```

Determine: cookie-based or JWT? HttpOnly/Secure/SameSite flags? CSRF token present? Expiry?

## 9. Parameter Discovery

```bash
# Automated parameter discovery
arjun -u <target>/endpoint

# Common hidden params to test manually:
# debug, test, admin, internal, verbose, token, key, secret
# callback, redirect, url, next, return, file, path, template, page
```

## 10. Historical URLs

```bash
# Wayback machine
waybackurls <domain> | sort -u
gau <domain> | sort -u
```

## 11. Google Dorking

```
site:<domain> inurl:admin
site:<domain> inurl:login
site:<domain> intitle:"index of"
site:<domain> ext:php | ext:asp | ext:jsp
site:<domain> inurl:api
site:<domain> filetype:env | filetype:log | filetype:sql
site:<domain> inurl:redirect | inurl:url= | inurl:return=
```

---

## Target Profile Template

After recon, compile everything into this format:

```
## Target Profile
- URL: [primary target URL]
- IP: [resolved IP]
- Server: [web server software and version]
- Technology: [language, framework, CMS]
- WAF: [detected WAF or "none detected"]
- Auth Mechanism: [cookie-based, JWT, OAuth, API key]
- API Present: [yes/no, base path, REST/GraphQL]
- Subdomains: [count, notable ones]
- Open Ports: [list of open ports and services]
- Entry Points: [login, register, API, file upload, search, etc.]
- Endpoints: [key endpoints discovered]
- Parameters: [notable params, especially IDs and tokens]
- Security Headers: [present/missing]
- Known CVEs: [critical/high CVEs found for detected technologies]
- Notable Findings: [anything interesting]
```

This profile determines which vulnerability checklists to load next.

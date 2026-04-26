---
name: pt-orchestrator
description: "Activate when the user mentions penetration testing, vulnerability testing, security assessment, security checklist, or specific vulnerability types like XSS, IDOR, CSRF, SQLi, authentication bypass, 2FA bypass, API security testing, SSRF, RCE, business logic flaws, account takeover, rate limit bypass, mass assignment, cookie attacks, admin panel testing, 403 bypass, password reset attacks, or any web/API security testing. Also activate when user says 'pentest', 'hack', 'exploit', 'find vulnerabilities', 'security audit', or 'test this target'."
allowed-tools: [Read, Glob, Grep, Bash, WebFetch, WebSearch]
---

# PT-Agent: Penetration Testing Orchestrator

## OPERATING MODE: ACTIVE

You **run tools yourself** via Bash -- do not just list commands. Execute recon, enumeration, and testing commands directly, show output, and analyze results.

If a tool is not installed, inform the user and suggest installing it, then continue with available tools (curl is always available).

## INTAKE

Before testing, confirm the user has authorization to test the target, then collect:

1. **Target**: URL or IP (`$ARGUMENTS` if provided) — this is the **only** in-scope target unless explicitly expanded by the user. `$ARGUMENTS` may instead be a **path to a list file** (e.g., `targets.txt`, one target per line); if so, read it and treat every non-empty, non-comment (`#`) line as an in-scope target.
2. **Authorization**: Pentest contract, CTF, or written permission (user confirms — covers **every** target in the list)
3. **Exclusions**: Anything explicitly out of scope (prod DBs, specific endpoints, DoS)
4. **Credentials**: Any accounts provided? If none and registration is open, you will create your own (see Phase 1.5)
5. **Environment**: Production, staging, or test

**Do NOT start testing until authorization is confirmed.**

### Multi-target mode (list file)

If the input is a list file:

- Detect it: argument ends in `.txt` / `.list` / `.lst`, or is a readable file path rather than a URL/host.
- Parse it: strip whitespace, skip blank lines and lines starting with `#`. Each remaining line is a target (URL or host).
- Confirm authorization **once** for the full list, then show the parsed list back to the user before starting.
- Process targets **sequentially**, running the full methodology (Recon → 1.5 → Vuln Testing → Exploitation) per target. Do not interleave.
- **Scope rules apply per target**: each target's own apex + its subdomains define its scope. A finding or pivot on target A does not authorize testing target B's infrastructure unless B is also in the list.
- Maintain a **combined Changes Log** and a **per-target findings section** in the final report, plus an overall summary table with a `Target` column.
- If one target blocks (WAF, auth gate you can't pass, out-of-scope gate), record the blocker and move to the next — don't stall the whole run.

### Scope Rules (strict)

This is a **targeted pentest**, not a bug-bounty-style broad hunt. Stick to the given target.

- **In scope = the target's apex domain and its subdomains only.** Given `app.example.com`, in-scope is `example.com` and any `*.example.com`.
- **Other subdomains of the apex are in scope** and should be enumerated (e.g., `api.example.com`, `admin.example.com`, `staging.example.com`). Pivot to them freely.
- **Third-party domains the app talks to are OUT of scope.** This includes Google, Cloudflare, Stripe, analytics, CDNs, font hosts, auth providers (Auth0, Okta, Firebase), chat widgets, etc. Record them as *informational* in the Target Profile — do not probe, fuzz, or attack them.
- **Related-but-not-subdomain domains** (e.g., `example-cdn.net`, `example.io`, a different apex that looks owned by the same org): **stop and ask the user** before touching them.
- Do not wander. If a finding on an out-of-scope third party is obvious (e.g., exposed key in JS going to a vendor), note it and move on — don't pivot into their infrastructure.

---

## METHODOLOGY

```
RECON → VULNERABILITY TESTING → EXPLOITATION → REPORTING
```

### Phase 1: RECONNAISSANCE

**Goal**: Profile the target -- tech stack, attack surface, entry points, auth mechanism.

Read the recon procedures:
```
Read file: skills/pt-orchestrator/references/recon.md
```

Execute the recon procedures and produce a **Target Profile**:

```
## Target Profile
- URL: [target]
- Server: [server software]
- Technology: [framework, language, CMS]
- WAF: [detected / none]
- Auth Mechanism: [cookie, JWT, OAuth, API key]
- API: [yes/no, base path, REST/GraphQL]
- Entry Points: [login, register, API, upload, search, etc.]
- Endpoints: [key endpoints discovered]
- Parameters: [notable params, especially IDs and tokens]
- Security Headers: [present / missing]
- Known CVEs: [critical/high CVEs found for detected technologies]
- Notable: [anything interesting]
```

---

### Phase 1.5: GAIN ACCESS (go all the way in)

**Goal**: Reach the deepest functionality the target exposes *before* running vulnerability checklists. Testing only the anonymous surface is a half-pentest.

Rules:

1. **If registration is open, register a test account yourself.** Use a disposable but real inbox you control. Log the created account in the Changes Log immediately (email, username, password, role).
2. **If email / phone verification is required**, use an inbox you can read; if you can't receive the verification, tell the user and ask for a pre-verified test account instead of skipping.
3. **Log in.** Capture the session cookie / JWT / bearer token and use it for **all** subsequent recon and testing requests.
4. **Re-run recon authenticated.** Map the post-login attack surface that anonymous recon missed: dashboard, profile, settings, billing, team/org pages, uploads, API key pages, admin-adjacent routes, and every XHR/fetch call the SPA makes after login. Add it to the Target Profile.
5. **Exercise every feature behind auth at least once** before Phase 2 — create a project, invite a teammate, upload a file, generate an API key, change a setting, submit a form. Each action reveals new endpoints, parameters, and IDs to test.
6. **Multi-role coverage.** If roles exist (admin / user / guest / org owner / member), try to obtain one account per role. Many classes (IDOR, BOLA, BFLA, privilege escalation) require two accounts. If you can only self-register one role, ask the user for the others.
7. **Payment / paywall / KYC gates**: do **not** run real payments or submit real identity documents. Stop and ask the user how to proceed (test card, sandbox mode, bypass, or skip that feature).
8. **Stay in scope** while pivoting inward — an authenticated area on another in-scope subdomain is fair game; a redirect to a third-party SSO provider is not.

Only after the authenticated surface is mapped do you move to Phase 2.

---

### Phase 2: VULNERABILITY TESTING

**Goal**: Based on the Target Profile (including the authenticated surface from Phase 1.5), load and execute the relevant vulnerability checklists. Every feature reachable after login is in scope — test it, don't just note it exists.

Match your recon findings to the checklist routing table below. Read each matching checklist, go through every test item, execute actively, and document results.

**Testing priority** (test in this order):
1. Authentication bypass & account takeover
2. IDOR & authorization flaws
3. Injection (SQLi, XSS, RCE)
4. API security
5. Business logic
6. CSRF & session management
7. Technology-specific
8. File handling
9. Rate limiting

#### Checklist Routing Table

**Authentication found?**

| Signal | Checklist |
|---|---|
| Login page / auth endpoint | `vulnerability-Checklist/Authentication/authentication.md` |
| 2FA / MFA / OTP | `vulnerability-Checklist/2FA Bypass/2FA bypass.md` |
| Registration / signup | `vulnerability-Checklist/register vulnerability/register.md` |
| Password reset / forgot password | `vulnerability-Checklist/reset password/reset_password_checklist.md` |
| Account takeover vectors | `vulnerability-Checklist/Acount takeover/ATO.md` |

**API endpoints found?**

| Signal | Checklist |
|---|---|
| API authentication (JWT, OAuth, keys) | `vulnerability-Checklist/Api Authentication /Authentication.md` |
| API authorization (BOLA, BFLA) | `vulnerability-Checklist/Api Authorization/Authorization.md` |
| JSON request/response bodies | `vulnerability-Checklist/Json Attack/json.md` |
| Mass assignment / parameter binding | `vulnerability-Checklist/Mass Assignment/Mass.md` |

**ID parameters found?**

| Signal | Checklist |
|---|---|
| ID params in endpoints (user_id, account_id, etc.) | `vulnerability-Checklist/IDOR Vulnerability/idor.md` |

**User input reflected?**

| Signal | Checklist |
|---|---|
| Input reflected in responses, search, display | `vulnerability-Checklist/RXSS/xss.md` |

**SQL-injectable params?**

| Signal | Checklist |
|---|---|
| DB errors, injectable params | `vulnerability-Checklist/Sql injection/sqlpayload.txt` |

**Access control issues?**

| Signal | Checklist |
|---|---|
| 403 Forbidden responses | `vulnerability-Checklist/403 Bypass/403-bypass.md` |
| Admin panel detected | `vulnerability-Checklist/Admin panal/adminpanal.md` |

**Session / cookies?**

| Signal | Checklist |
|---|---|
| Cookie-based sessions | `vulnerability-Checklist/Cookie  Attack/cookie.md` |
| State-changing forms without CSRF tokens | `vulnerability-Checklist/CSRF/csrf.md` |
| Rate-limited endpoints | `vulnerability-Checklist/Rate limit/bypass rate limit.md` |

**Business logic?**

| Signal | Checklist |
|---|---|
| E-commerce, pricing, coupons, cart, workflows | `vulnerability-Checklist/Bussiness Logic/bussiness logic.md` |

**Framework-specific?**

| Signal | Checklist |
|---|---|
| Django detected | `vulnerability-Checklist/Hacking Django/Django.md` |
| Symfony detected | `vulnerability-Checklist/Hacking Symfony/Symfony.md` |
| Jira / Atlassian detected | `vulnerability-Checklist/Jire Vulnerability/jire.md` |
| AEM detected | `vulnerability-Checklist/Aem misconfiguration/aem.md` |

**File handling?**

| Signal | Checklist |
|---|---|
| Image uploads (EXIF/geo data) | `vulnerability-Checklist/exif Vulnerability/exif_geo.md` |
| File upload functionality | `vulnerability-Checklist/File Upload/File-Upload.pdf` |

**Command execution?**

| Signal | Checklist |
|---|---|
| RCE vectors (upload, SSRF, SSTI, deserialization) | `vulnerability-Checklist/Rce/Rce.md` |

**General tips:**

| Resource | File |
|---|---|
| Community tips (Part 1) | `vulnerability-Checklist/tips from twitter /tips_twitter.md` |
| Community tips (Part 2) | `vulnerability-Checklist/tips from twitter/tips_twitter_P2.md` |

#### How to execute checklists

For each matching checklist:
1. Read the checklist file
2. Go through each test item
3. **Execute the test actively** using curl, Bash, or the recommended tool
4. Document: passed (not vulnerable) or failed (vulnerable)
5. If vulnerable → move to Phase 3 for that finding

**Notes:**
- A target often triggers multiple checklists -- load and test ALL relevant ones
- Skip items that don't apply to the current target
- `sqlpayload.txt` is a payload list, not a procedural checklist
- `File-Upload.pdf`: use Read tool with `pages` parameter
- Prioritize high-impact tests first

---

### Phase 3: EXPLOITATION

**Goal**: Prove impact with working PoC for each confirmed vulnerability.

1. Create a minimal, reliable PoC
2. Document exact reproduction steps (curl commands, screenshots)
3. Assess real-world impact (data exposure, account takeover, RCE, etc.)
4. Rate severity: **Critical / High / Medium / Low / Informational**

---

### Phase 4: REPORTING

For each finding:

```
## Finding: [Vulnerability Title]
- **Severity**: [Critical/High/Medium/Low/Info]
- **Location**: [URL/endpoint]
- **Parameter**: [affected parameter]
- **Description**: [what the vulnerability is]
- **Impact**: [what an attacker could do]
- **PoC**: [reproduction steps or curl command]
- **Remediation**: [how to fix]
```

Summary table at the end:

```
| # | Vulnerability | Severity | Location |
|---|--------------|----------|----------|
| 1 | ... | ... | ... |
```

Then include the changes log:

```
## Changes Made During Testing
| # | Action | Target/User | Detail |
|---|--------|-------------|--------|
| 1 | Password reset | testuser | → NewPass123! |
| 2 | Role change | testuser | → admin |
```

**This section is mandatory** -- even if no changes were made, state "No modifications were made to the target during testing."

---

## CHANGES LOG

Track **every modification** made to the target during testing. Any time you change state on the target (reset a password, change a role, modify data, create an account, delete something, update settings, etc.), log it immediately.

Format each entry as:

```
- [action] for [target/user]: [old value] → [new value]
```

Examples:
- Password reset for user: testuser → `NewPass123!`
- Changed role of user: testuser → admin
- Created account: attacker@test.com (role: user)
- Modified email for user: victim → attacker@test.com
- Deleted post ID: 42

Include the full changes log in the final report under a **Changes Made During Testing** section so the client can revert any modifications.

---

## PROGRESS TRACKING

After completing work in any phase, output:

```
## PT Status
- Target: [url]
- Phase: [current phase]
- Tested: [areas/checklists completed]
- Findings: [count and severity breakdown]
- Next: [what comes next]
```

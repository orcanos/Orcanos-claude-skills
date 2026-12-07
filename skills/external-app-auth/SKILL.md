---
name: orcanos-external-app-integration
description: Add "Open from Orcanos" sign-in to any external application, in any language or framework — receive and verify the signed launch POST from Orcanos (token + account_origin), confirm the token with QW_Login, keep it in a server-side session, and sign every Orcanos REST API call with the app secret (HMAC-SHA256), for one or many Orcanos customer accounts. Use whenever the user mentions Orcanos external app, Orcanos launch, open from Orcanos, Orcanos SSO / auto-login, Orcanos API authentication, X-App-Id, X-Signature, account_origin, App Key / App secret from Orcanos, or asks for code that receives a launch from Orcanos or calls the Orcanos API as the logged-in Orcanos user — even if they do not say "HMAC" or name the language.
---

> **Single-file edition.** Everything from the `orcanos-external-app-integration` folder is in this one file.
> Files from the folder are embedded at the end under [Embedded files](#embedded-files), each under its original path.
> To rebuild the folder, save each embedded block to the path in its heading.

```text
orcanos-external-app-integration/
  SKILL.md                      <- this file (main part)
  references/
    onboarding.md               <- what Orcanos needs / provides, steps, acceptance test
    examples/
      python_flask.py  node_express.js  dotnet.cs  java.java  php.php  react.jsx
  scripts/
    orcanos_sign.py             <- signature calculator / self-test (debug 401s)
```


# Orcanos External App Integration

You are adding the **external app backend** side of the Orcanos launch integration to the user's application.
Orcanos already does its side. Follow this spec exactly — every byte of a signed string matters.

What the user gets when you are done:
- A user logged in to Orcanos clicks the app's button and is signed in to the app with no second login.
- The app calls the Orcanos REST API as that user, with that user's Orcanos permissions.
- Access ends when the user logs out of Orcanos; it slides while the user works (Orcanos idle time).
- One app can serve many Orcanos customer accounts.

> **What's new in this edition (2026-12-07)**, learned from the first multi-account deployment:
> the token is **bound to its account** (rule 7, §6), a relaunch **reuses the token** so a remembered refusal must be cleared (§5 step 7, §7),
> the front end signs the user out on **any** 401 without flashing an error (§7a), a **deployment checklist** (§13),
> a **diagnostic log line** for Orcanos 401s (§7), and **troubleshooting by symptom** with the reasons Orcanos support reads in its log (§12).

Before you write code, read [references/onboarding.md](#file-references-onboarding-md) if the user asks what to send to / expect from Orcanos.
Working examples (signing verified against the test vectors): [references/examples/](#embedded-files)
(`python_flask.py`, `node_express.js`, `dotnet.cs`, `java.java`, `php.php`, `react.jsx`).
To debug a 401, compute the expected signatures with [scripts/orcanos_sign.py](#file-scripts-orcanos-sign-py).

## 0. How it works (overview)

1. **User clicks the button in Orcanos** → `https://app.orcanos.com/<account>/web/externalapp/launch?app=<App Key>`.
   Orcanos checks the login, reads the app registration, and creates (or reuses) a token for this user + Orcanos session + app.
2. **Orcanos auto-POSTs the browser to the app**:
   `<launch URL>?account_origin=https://app.orcanos.com/<account>/[&fixed values]` with body `token`, `timestamp`,
   `signature` = HMAC(secret, `timestamp\naccount_origin\ntoken`).
3. **The app's backend checks the launch**: `account_origin` on an Orcanos domain (first), timestamp ≤ 60 s old, signature, `account_origin` in its account list,
   signature not seen before, then confirms the token with a signed `QW_Login` call and takes the user from that answer.
   It creates its own session `{account_origin, api_base, token, user}` and 303-redirects to a clean page (e.g. `page=dashboard`).
4. **Every Orcanos API call** goes to `account_origin + api/v2/Json/<method>` with `Authorization: Bearer <token>`,
   `X-App-Id`, `X-Timestamp`, `X-Signature`. Orcanos runs it as that user, with that user's permissions.
5. **Session end**: each call slides the token by the user's Orcanos idle time. Orcanos logout, password change or idle
   timeout revokes it → next call gets 401 → the app ends its session and says "open the app again from Orcanos".

Details: launch in §5, API signing in §6, responses and session end in §7.

## 1. Terms

| Term | Meaning |
|---|---|
| Orcanos account | One customer, e.g. `https://app.orcanos.com/orcanos/`. Own users, database and API. |
| `account_origin` | The account URL Orcanos sends with every launch: scheme, host, account name, **trailing slash**. Signed. |
| App Key | Public id of the app (e.g. `external-app-01`), from Orcanos. Sent as `X-App-Id`. |
| App secret | Shared secret from Orcanos. **Backend only.** |
| Token | Opaque string from Orcanos, one per user + Orcanos session + app. Not a JWT — never parse it. |
| API base | `account_origin` without the trailing `/` + `/api/v2`, e.g. `https://app.orcanos.com/orcanos/api/v2` |

## 2. Before you code

1. **Inspect the project.** Detect language, framework, routing, config system, session support, existing login.
   Match their conventions. Add files and routes; do not restructure unrelated code.
2. **Ask once for missing inputs** (single message), use placeholders, never invent real values:

   | Input | Example |
   |---|---|
   | App Key | `external-app-01` |
   | App secret | from an environment variable / vault — never pasted into code or chat |
   | Launch route (path of the URL registered in Orcanos) | `/orcanos/launch` |
   | Orcanos accounts the app serves | `https://app.orcanos.com/orcanos/` (comma-separated list) |
   | Allowed `account_origin` domains (only to change the default) | default `orcanos.com,orcanos.ai`; local dev adds `localhost`; on-premise Orcanos: the customer's domain |
   | Orcanos endpoints the app will call | `GET /Json/QW_Get_Object_Relations?ID=…` |
   | Local development only: separate REST URL | `http://localhost:59867/v2` (Orcanos dev boxes host the API apart from the site) |

3. **Keep any existing login.** The Orcanos launch is an additional way in. If the app has no login, the launch is the only way in.

## 3. Absolute rules (never break)

1. The secret and the token live only on the backend. Never in browser JS, mobile apps, URLs, cookies, local storage, logs, Git or error messages.
2. The secret is never sent anywhere. Only signatures travel.
3. Compare signatures in constant time.
4. Sign exactly the bytes you send (same path, same query string, same body bytes).
5. HTTPS only. Only call `account_origin` values from the configured account list — never an API host taken blindly from a request.
   `account_origin` must be on an Orcanos domain: its host is `orcanos.com` or `orcanos.ai` or a subdomain of either
   (`*.orcanos.com`, `*.orcanos.ai`; setting `ORCANOS_ALLOWED_DOMAINS` overrides the list). Reject anything else **before any other use** of the value.
6. Never log the token, the secret, signatures or the Authorization header.
7. **One token, one account.** Each Orcanos account is its own system (own users, own database), while your app may serve many.
   Store the token **together with the `account_origin` it came from**, and make the API client **refuse** to send it to any URL
   that does not start with that `account_origin` — even if a bug, a shared cache or a mixed-up session tries. A token must never reach another account.

## 4. Signature algorithm (used everywhere)

```
signature = lowercase_hex( HMAC_SHA256( key = secret as UTF-8 bytes,
                                        message = signed_string as UTF-8 bytes ) )
```
- `signed_string` = the listed fields joined with `\n` (LF, 0x0A). No trailing newline, no `\r`.
- Timestamps are Unix seconds (UTC) as a decimal string.
- The secret is used as text — do not base64-decode it.

## 5. Part A — the launch route

Orcanos makes the browser POST to the registered launch URL:

```
POST <launch URL>?account_origin=<url-encoded account URL>[&<fixed values registered in Orcanos, e.g. page=dashboard>]
Content-Type: application/x-www-form-urlencoded

token=<token>&timestamp=<unix seconds>&signature=<hex>
```

Signed string (3 lines):
```
<timestamp>
<account_origin>      exactly as received, after URL-decoding (keep the trailing slash)
<token>
```

The route: accepts **POST** at exactly the registered path, needs no existing session, is **exempt from CSRF /
anti-forgery** (the signature protects it), reads `account_origin` and hints from the **query** and the rest from the **body**.
A `GET` to it shows "Please open this application from Orcanos."

Steps, in this order. Any failure → generic 401 page (403 for step 3), no session, do not say which check failed:

0. **Domain check, before anything else touches `account_origin`**: it is `http(s)://host[:port][/path]` with no user
   info, query, fragment, backslash or white space, and `host` (lower case, trailing `.` removed) equals an allowed domain
   or ends with `.` + an allowed domain. Allowed domains = `ORCANOS_ALLOWED_DOMAINS` (comma separated), default
   `orcanos.com,orcanos.ai`. So `app.orcanos.com` passes; `evilorcanos.com`, `orcanos.com.evil.net`,
   `app.orcanos.com@evil.com` fail.
1. `account_origin`, `token`, `timestamp`, `signature` all present; `|now − timestamp| ≤ 60` seconds.
2. Recompute the signature and compare in constant time.
3. `account_origin` (case-insensitive) is in the configured account list.
4. **Replay check on the signature**: reject if seen in the last 2 minutes, else store it for 2 minutes
   (Redis / DB table when there is more than one server). **Do not key this on the token** — Orcanos sends the same
   token again when the user clicks the button a second time.
5. `api_base = account_origin.rstrip("/") + "/api/v2"` (local dev: the configured REST override instead).
6. **Confirm the token with Orcanos**: signed `POST {api_base}/Json/QW_Login` with an empty body (Part B).
   Require HTTP 200 and `IsSuccess: true`. The user = `Data.User_details.User_name` (display: `Display_name`,
   account: `Virtual_dir`). Take the user only from this answer.
7. Create a server-side session `{ account_origin, api_base, token, user }` — the token is stored **with** its `account_origin` (rule 7).
   Regenerate the session id (and drop the browser's previous session, if any).
   Cookie holds only the opaque session id: `HttpOnly; Secure; SameSite=Lax`; when the app is served under a path prefix
   (e.g. `https://host/myapp/`), set the cookie `Path` to that prefix. `SameSite=Lax` works here: the launch is a top-level navigation.
   **If the app remembers tokens that Orcanos refused** (§7), clear that mark now — Orcanos sends the **same token** on a relaunch
   from the same Orcanos session, and a stale "ended" mark would end the brand-new session on its first request.
8. Respond **303** to a clean page. A hint such as `page=dashboard` may pick one of **the app's own routes**
   (whitelist / regex like `^[a-z0-9-]{1,40}$`); never redirect to a URL taken from the query.
   Send `Cache-Control: no-store` and `Referrer-Policy: no-referrer`.

If the same user/account already has a session with the same token you may reuse it; otherwise replace it.

## 6. Part B — sign every Orcanos API call

URL: `{api_base}/Json/<method>` — e.g. `https://app.orcanos.com/orcanos/api/v2/Json/QW_Get_Object_Relations?ID=30829`

| Header | Value |
|---|---|
| `Authorization` | `Bearer <token>` |
| `X-App-Id` | App Key |
| `X-Timestamp` | Unix seconds, fresh per request (Orcanos allows ±5 minutes) |
| `X-Signature` | signature of the string below |

Signed string (6 lines):
```
<METHOD>              uppercase
<path + query>        exactly as sent after the host, e.g. /orcanos/api/v2/Json/QW_Get_Object_Relations?ID=30829
<timestamp>           same as X-Timestamp
<app key>
<token>
<sha256 hex of the body bytes>     empty body: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```
- Build the final URL string first, sign its path+query, then send exactly that string (no re-encoding or re-ordering by the HTTP library).
- JSON: serialize once, hash those bytes, send the same bytes with `Content-Type: application/json`.
- Do not send Orcanos username/password headers.
- Put this in **one** API client wrapper used by every Orcanos call in the app.
- In that wrapper, **before signing**, check that the full URL starts with the session's `account_origin` (case-insensitive);
  otherwise do not send, and log an error naming only the method and host (rule 7).
- Behind a proxy or load balancer, sign the URL **you** send to Orcanos — never your own incoming request's URL.

## 7. Responses and session end

| Response | Action |
|---|---|
| 200, `IsSuccess: true` | Result in `Data`. |
| 200, `IsSuccess: false` | Show `Message` (e.g. no permission on that item). |
| 401 `{"IsSuccess":false,"Message":"Unauthorized"}` | End the local session; show "Your Orcanos session has ended. Open the app again from Orcanos." Do not retry. |
| 403 | Show "Not permitted". Do not retry. (Reserved; not returned today.) |

Lifetime: the token works while the user is logged in to Orcanos; every successful call slides it by the user's
Orcanos idle time. It ends on Orcanos logout, password change, user disabled, app deactivated. No refresh call.
Optional: keep the app's own idle timeout ≤ the Orcanos one, and make a cheap signed call now and then while the
user is active only inside the app, so Orcanos does not idle the token out.

App logout clears only the app's session (it does not log the user out of Orcanos).

**Ending the session on a 401 — keep it correct with several sessions and servers.** A simple way: on an Orcanos 401,
mark the token as ended (keyed on a SHA-256 of the token, never the token itself) and have every session check refuse a
session whose token is marked. Then:
- **Clear the mark when a launch confirms the same token again** (§5 step 7) — Orcanos reuses tokens on a relaunch.
  Without this, a token refused once (an Orcanos outage, a configuration fix on either side) keeps bouncing the user to
  the login page for as long as the mark lives.
- **Every** session check applies it — including the "who am I / session status" endpoint the front end polls (§7a).
- With more than one app server, keep the mark in shared storage (Redis / DB), or accept that each server learns of the 401 on its own next call.

**Log a safe diagnostic line on every Orcanos 401** — it is what Orcanos support needs and it contains no secret:
```
Orcanos 401 on POST <host> - Signed: method=POST path+query=/<account>/api/v2/Json/QW_Login X-Timestamp=<ts> X-App-Id=<app key> body_sha256=<hex> body_bytes=<n> (UTC now <yyyy-mm-dd hh:mm:ss>)
```
Never add the token, the signature, the secret or the Authorization header to it. Log each launch refusal with its reason
(domain not allowed, missing field / stale timestamp, bad signature, unknown account, replay, `QW_Login` refused, app key/secret
not configured) — the user only sees the generic page, so the log is the only place the reason exists.

## 7a. Front end: back to the login screen on any 401

Orcanos does not notify your app of a logout — your app learns it at its **next Orcanos call**. The page that made that
call must not show the raw error and leave the user "signed in" with broken pages:

1. Wrap the front end's HTTP client **once** (e.g. a `fetch` wrapper installed before the first render). On a 401 from
   **your own** API (not the sign-in, status or launch routes):
2. **Hold** that response and ask your session-status endpoint (one shared request for all 401s that arrive meanwhile).
   The status endpoint must not extend the session.
3. Status also 401 → the session is gone: send the user to your sign-in / "open from Orcanos" screen with the server's reason
   ("Your Orcanos session has ended. Open the app again from Orcanos."), and **never hand the held 401 to the page** — it
   would flash its error text for a moment before the redirect.
4. Status 200 (or unreachable) → give the page its 401 as usual. A route that refuses for another reason must never sign anybody out.

See [references/examples/react.jsx](#file-references-examples-react-jsx).

## 8. What to produce

1. Config loading: `ORCANOS_APP_KEY`, `ORCANOS_APP_SECRET`, `ORCANOS_ACCOUNTS`, `ORCANOS_LAUNCH_PATH`,
   optional `ORCANOS_ALLOWED_DOMAINS` (default `orcanos.com,orcanos.ai`), optional dev-only `ORCANOS_API_BASE_OVERRIDE`.
2. Signing helper (Section 4) and the API client wrapper (Part B).
3. The launch route (Part A) and its replay store.
4. A session guard for protected pages/APIs ("Please open this application from Orcanos").
5. 401/403 handling (Section 7) and the front-end 401 guard (Section 7a).
6. Unit tests using the test vectors (Section 10), plus tests: correctly signed `account_origin` off the allowed
   domains (`https://evilorcanos.com/x/`, `https://orcanos.com.evil.net/x/`) → 401, tampered `account_origin` → 401,
   unknown account → 403, replayed launch → 401, old timestamp → 401, `page=//evil.example` → redirect `/`,
   **a token is never sent to another account's URL**, **a relaunch with a token that was refused before opens a working
   session**, **after an Orcanos 401 the session-status endpoint answers 401**.
7. A short README note: the exact launch URL to send to Orcanos, and the settings.
Comment each signed-string construction with "field order: Orcanos external app spec".

## 9. Frameworks — where things go

| Stack | Launch route | Session | CSRF exemption |
|---|---|---|---|
| ASP.NET MVC / Core | `[HttpPost]` action, `Request.QueryString` / `Request.Query` for `account_origin` | server session or distributed cache | no `[ValidateAntiForgeryToken]` on it / `[IgnoreAntiforgeryToken]` |
| Spring Boot | `@PostMapping`, `@RequestParam("account_origin")` | `HttpSession` + `changeSessionId()` | exclude the path in Spring Security CSRF |
| Express / Node | `express.urlencoded()` on that route, `req.query.account_origin` | server store keyed by cookie | skip csurf on that route |
| Django / Flask / FastAPI | POST view; `request.GET` / `request.args` / `request.query_params` | server-side session | `@csrf_exempt` / none / none |
| PHP | `$_GET['account_origin']`, `$_POST[...]` | `session_regenerate_id(true)` | exclude from the CSRF middleware |
| SPA (React/Vue/Angular) | never in the browser — the launch goes to the backend | backend cookie | — |

## 10. Test vectors (must match)

```
secret         = test-secret-0123456789
app key        = external-app-01
token          = TOKEN_abc123
timestamp      = 1767225600
account_origin = https://app.orcanos.com/orcanos/
```
| Case | Signed string (`\n` = real line feed) | Expected signature |
|---|---|---|
| Launch | `1767225600\nhttps://app.orcanos.com/orcanos/\nTOKEN_abc123` | `bdb4e1f9134ef652fa3116a57a3a7607ea3a3a28e6ee83e50a058d7e08870fa7` |
| GET, no body | `GET\n/orcanos/api/v2/Json/QW_Get_Object_Relations?ID=30829\n1767225600\nexternal-app-01\nTOKEN_abc123\ne3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | `6367516e5795abcb063f7f879f4a2eab12020a6d4dcd9725ba944988788c8344` |
| POST `{"name":"Demo"}` | `POST\n/orcanos/api/v2/Json/QW_Add_Object\n1767225600\nexternal-app-01\nTOKEN_abc123\nfdef97059d5819ef64f84034018a887b8591f398da5cbbe240376ca81f1444bb` | `d56405f34e4e925352bbd4d46b740ea3ed777b568ca05d7f8e426653a76db932` |
| QW_Login, empty body | `POST\n/orcanos/api/v2/Json/QW_Login\n1767225600\nexternal-app-01\nTOKEN_abc123\ne3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` | `e431af7686d6a3120b424aafa00c987820949ae3859d9cea6aa02d583dc68bb9` |

## 11. Standard library building blocks

| Language | HMAC-SHA256 | SHA-256 | Random | Constant-time compare |
|---|---|---|---|---|
| C# / .NET | `HMACSHA256` | `SHA256.Create()` | `RandomNumberGenerator` | `CryptographicOperations.FixedTimeEquals` or XOR loop |
| Java | `Mac.getInstance("HmacSHA256")` | `MessageDigest("SHA-256")` | `SecureRandom` | `MessageDigest.isEqual` |
| Node.js | `crypto.createHmac('sha256', key)` | `crypto.createHash('sha256')` | `crypto.randomBytes` | `crypto.timingSafeEqual` |
| Python | `hmac.new(key, msg, hashlib.sha256)` | `hashlib.sha256` | `secrets.token_urlsafe` | `hmac.compare_digest` |
| PHP | `hash_hmac('sha256', $msg, $key)` | `hash('sha256', $body)` | `random_bytes` | `hash_equals` |
| Go | `hmac.New(sha256.New, key)` | `sha256.Sum256` | `crypto/rand` | `hmac.Equal` |
| Ruby | `OpenSSL::HMAC.hexdigest('SHA256', key, msg)` | `Digest::SHA256` | `SecureRandom` | `Rack::Utils.secure_compare` |

Use built-in crypto; do not add third-party crypto packages.

## 12. Troubleshooting (Orcanos answers a bare 401 on purpose)

1. Launch 401 in the app: wrong secret; `account_origin` not URL-decoded or changed (slash removed, lower/upper case) before
   signing; old launch format still in code (`POST\n/launch\n…` or an `app_id` field).
2. `QW_Login` 401: API URL not built from `account_origin` (account or `/api/v2` missing), signed path ≠ sent path, wrong App Key case.
3. Second click from Orcanos refused: replay check keyed on the token instead of the signature.
4. GET works, POST 401: body re-serialized or hashed from different bytes.
5. Random 401s on one server: clock off by > 5 minutes (NTP); milliseconds instead of seconds.
6. Never matches: `\r\n`, trailing newline, uppercase hex, base64-decoded secret, secret with whitespace.
7. Worked, then 401 everywhere: user logged out of Orcanos or idle → relaunch.
Orcanos support can see the exact reason in the server log: send them the time, the account and the App Key.

### By symptom

| What the user sees / your log says | Cause → fix |
|---|---|
| Every launch refused; log: app key / secret **not configured** | The settings never reached the running app (secret not passed to the container / service, or the runtime is not allowed to read it). See §13. |
| Deployment never becomes healthy after adding the two secrets | The runtime identity is not allowed to read the new secret entries (e.g. a read policy that lists each secret by name). Add them, restart. |
| Launch refused; log: **bad signature** (launch) | Secret differs from the one registered in that Orcanos account, or `account_origin` changed before signing. |
| Launch passes the signature, then **`QW_Login` answers 401** | The secret is proven right (the launch signature passed), so the cause is in the API check — send Orcanos support your diagnostic line (§7); the reasons it can see are listed below. |
| Signed in, then **straight back to the login page** | A token refused once is still marked ended; Orcanos reuses the token on relaunch → clear the mark on a confirmed launch (§7). A new Orcanos login (new token) or an app restart also clears it. |
| After logging out of Orcanos, pages show an error instead of the login screen | No front-end 401 guard, or the status endpoint does not check the ended mark (§7, §7a). |
| The error text **flashes** before the login screen | The 401 reached the page before the session check answered — hold it (§7a step 3). |
| Launch for one customer account refused with "account not allowed" | That `account_origin` is not in the app's account list (§2) — add it. |

**Reasons Orcanos support can read in its API log** for a 401 on a signed call: *malformed headers* (missing header,
signature not 64 hex, token > 128 chars) · *timestamp outside window* (±5 min) · *unknown or inactive app* ·
*app secret could not be decrypted* (Orcanos-side configuration) · *token not found or expired* · *token issued for another app* ·
*bad signature* · *user no longer active* · *user no longer logged in to Orcanos*. Orcanos verifies the path **as it received it** —
a proxy or rewrite on the Orcanos side that changes the path breaks every signature; that is for Orcanos to fix, not your app.

## 13. Deployment checklist

1. **Secrets:** `ORCANOS_APP_KEY` and `ORCANOS_APP_SECRET` live in the platform's secret store (Key Vault, Secrets Manager,
   Kubernetes secret, `fly secrets` …), stored as **plain text values** (not a JSON object), with no trailing space or newline.
   Never in the image, the repository or a build argument.
2. **Wiring:** the service definition references both, and the runtime identity is **allowed to read** them. A referenced
   secret the runtime cannot read usually stops the container from starting at all.
3. **Startup line:** log whether the integration is ON (and the App Key — never the secret), so a missing setting is visible at once.
4. **Launch URL** to register in Orcanos = your public base URL **including any path prefix** + the launch route,
   e.g. `https://partnerapp.com/myapp/orcanos/launch`. HTTPS, POST, exact string.
5. **Every environment** (test, staging, production, each region) needs its own secret entries and its own registration in
   the Orcanos accounts it serves; one Orcanos account sends to one launch URL.
6. **Clocks:** NTP on every server (launch window 60 s, API window ±5 min).
7. **Smoke test** after each deploy: launch from a test account, load one page that calls Orcanos, log out of Orcanos, click again → sign-in screen.

---

## Embedded files

<a id="file-references-onboarding-md"></a>
### File: `references/onboarding.md`

`````markdown
# Orcanos External App Integration — Onboarding

What each side gives the other to connect an external app to Orcanos with "Open from Orcanos" sign-in.
Technical rules: [../SKILL.md](../SKILL.md). Full design: "Orcanos External App Integration Workflow" v2.0.

## 1. What Orcanos needs from the external app team

| # | Item | Example / rule | Why |
|---|---|---|---|
| 1 | **Launch URL** | `https://partnerapp.com/orcanos/launch` — absolute **https**, accepts **POST**, no `#`, exact string (trailing slash matters) | Orcanos posts the signed launch only to this URL; the browser is restricted to its origin (CSP) |
| 2 | App name (and version) | `Partner Compliance Tool 2.1` | Shown to users and admins; registration record |
| 3 | Short description | One or two sentences | Registration record |
| 4 | **Orcanos accounts** that should get the app | `https://app.orcanos.com/orcanos/`, `https://app.orcanos.com/custb/` | The app is registered in each customer account separately |
| 5 | Fixed query values (optional) | `page=dashboard` — plain `name=value&…`, no `#`, no spaces, max 1000 chars, never `account_origin` | Orcanos appends them to the launch URL (unsigned hints) |
| 6 | **Orcanos API endpoints** the app will call | `GET /Json/QW_Get_Object_Relations`, `POST /Json/QW_Add_Object` | Review and support; future per-app API list |
| 7 | Technical contact | name, e-mail | Secret delivery, incidents, support |
| 8 | Confirmation of the security basics | signing on the backend only; secret in a vault / env variable; HTTPS; `account_origin` domain check first; NTP-synced clocks; no tokens or secrets in logs | Required before the secret is issued |
| 9 | Test evidence before go-live | unit tests pass the test vectors; end-to-end test on a test account (see §4) | Go-live gate |

## 2. What Orcanos provides to the external app team

| # | Item | Example / rule | Where the app keeps it |
|---|---|---|---|
| 1 | **App Key** | `external-app-01` (case-sensitive) | App config (`ORCANOS_APP_KEY`), sent as `X-App-Id` |
| 2 | **App secret** | long random string, delivered **only** through a password-manager share or vault — never e-mail or chat | Backend secret store (`ORCANOS_APP_SECRET`) |
| 3 | Account list | the `account_origin` values registered (one per customer), e.g. `https://app.orcanos.com/orcanos/` | App config (`ORCANOS_ACCOUNTS`) |
| 3a | Allowed `account_origin` domains | `orcanos.com`, `orcanos.ai` and their subdomains — the app rejects any other host **before any other use** of `account_origin`. Change only for local development (add `localhost`) or an on-premise Orcanos (the customer's domain) | App config (`ORCANOS_ALLOWED_DOMAINS`, default `orcanos.com,orcanos.ai`) |
| 4 | API base rule | `account_origin` + `api/v2` → `https://app.orcanos.com/orcanos/api/v2/Json/<method>` | Built per launch from `account_origin` |
| 5 | Launch format | query `account_origin` (+ fixed values), body `token`, `timestamp`, `signature` = HMAC(secret, `timestamp\naccount_origin\ntoken`) | SKILL.md Part A |
| 6 | API signing rule | headers `Authorization: Bearer`, `X-App-Id`, `X-Timestamp`, `X-Signature` = HMAC(secret, `METHOD\npath+query\ntimestamp\napp key\ntoken\nsha256(body)`) | SKILL.md Part B |
| 7 | Session rules | valid while the user is logged in to Orcanos; slides with the user's Orcanos idle time; ends on logout / password change; no refresh; 401 = end session and relaunch | SKILL.md §7 |
| 8 | Endpoint documentation | request / response examples for the agreed endpoints | Team docs |
| 9 | Documents | this skill folder (SKILL.md + examples + `orcanos_sign.py`), "External App Integration Guide" v2.0 | Team repository (without the secret) |
| 10 | Test account access | a test Orcanos account URL and a test user | Testing only |
| 11 | Launch link for Orcanos users | `https://app.orcanos.com/<account>/web/externalapp/launch?app=<App Key>` (button / Shortcuts panel) | Configured by Orcanos |

## 3. Steps to complete the integration

| # | Who | Step |
|---|---|---|
| 1 | App team | Choose the launch route; send items §1.1–§1.8 |
| 2 | Orcanos | Generate the secret; register the app in each requested account (`dbo.ExternalApp`: AppKey, URL, encrypted secret, optional Query_String, IsActive = 1) |
| 3 | Orcanos | Deliver App Key, secret (secure channel), account list, documents, test account |
| 4 | App team | Store the secret; implement with SKILL.md; unit tests with the test vectors |
| 5 | App team + Orcanos | End-to-end test (§4) on the test account |
| 6 | Orcanos | Add the launch button / shortcut for users; register in production accounts |
| 7 | Both | Go live; agree the support contact path |

## 4. End-to-end acceptance test

| # | Action | Expected |
|---|---|---|
| 1 | Log in to the Orcanos test account, open `…/web/externalapp/launch?app=<App Key>` | Browser lands in the app, signed in as the Orcanos user, no password asked |
| 2 | Use a feature that calls the Orcanos API | 200, data visible to that user only |
| 3 | Open the launch again from Orcanos | Works again (same token; the app does not refuse it) |
| 4 | Replay the same launch POST (e.g. browser back + resubmit) | Refused (401) |
| 5 | Change `account_origin` in the launch URL | Refused (401) |
| 5a | Send a correctly signed launch (`orcanos_sign.py`) with `account_origin=https://evilorcanos.com/x/` or `https://app.orcanos.com@evil.com/x/` | Refused (401) before any call to that host |
| 6 | Log out of Orcanos, then act in the app | Orcanos answers 401; the app goes straight to its sign-in screen with "open the app again from Orcanos" — no error text on the page first |
| 7 | Stay idle longer than the Orcanos idle time | Same as 6 |
| 8 | Log in to Orcanos again and relaunch | Signed in and stays signed in (a once-refused token does not bounce the user) |
| 9 | Two accounts in two browser profiles, both launched | Each sees only its own account's data; no call of one reaches the other account's URL |
| 10 | Check logs | No secret, token, signature or Authorization header anywhere; refusals carry a reason |

## 5. Ongoing operation

- **Secret leak:** tell Orcanos at once; Orcanos deactivates the app and issues a new secret.
- **New customer account:** the team asks Orcanos to register the app there and adds the `account_origin` to its account list.
- **Launch URL change:** send the new URL; Orcanos updates the registration (old URL stops immediately).
- **Support for a 401:** send the time of the call, the account and the App Key; Orcanos reads the exact reason in its server log.
`````

<a id="file-references-examples-python-flask-py"></a>
### File: `references/examples/python_flask.py`

`````python
import hashlib, hmac, json, os, re, secrets, time
from urllib.parse import urlsplit
import requests
from flask import Flask, abort, redirect, request

APP_KEY = os.environ["ORCANOS_APP_KEY"]            # sent as X-App-Id
SECRET = os.environ["ORCANOS_APP_SECRET"]
# Orcanos accounts (account_origin values) this app serves - recommended allow list
ACCOUNTS = {a.strip().lower() for a in os.environ.get("ORCANOS_ACCOUNTS", "").split(",") if a.strip()}
# account_origin must be on one of these domains or a subdomain (required). Local: add localhost;
# on-premise Orcanos: the customer's own domain.
ALLOWED_DOMAINS = [d.strip().lower().removeprefix("*.").strip(".")
                   for d in (os.environ.get("ORCANOS_ALLOWED_DOMAINS", "").strip() or "orcanos.com,orcanos.ai").split(",")
                   if d.strip().strip(".*")]
# scheme://host[:port][/path] only: no user info, query, fragment, backslash or space (one host for every parser)
ORIGIN_RE = re.compile(r"^https?://([A-Za-z0-9.-]{1,253})(?::\d{1,5})?(/[^\s\\?#@]*)?$")

def origin_allowed(origin: str) -> bool:
    m = ORIGIN_RE.fullmatch(origin)                # fullmatch: "$" alone also accepts a trailing newline
    host = m.group(1).lower().rstrip(".") if m else ""
    return bool(host) and any(host == d or host.endswith("." + d) for d in ALLOWED_DOMAINS)

app = Flask(__name__)
sessions, seen, ended = {}, {}, set()             # test only: use Redis or a database in production

def hmac_hex(msg: str) -> str:
    return hmac.new(SECRET.encode(), msg.encode(), hashlib.sha256).hexdigest()

def token_id(token: str) -> str:                   # remember tokens by hash, never the token itself
    return hashlib.sha256(token.encode()).hexdigest()

def call_orcanos(origin, api_base, token, method, relative, body=None):
    url = api_base + relative                      # relative = "/Json/QW_Get_Object_Relations?ID=30829"
    if not url.lower().startswith(origin.lower()):  # one token, one account: never send it elsewhere
        raise PermissionError("Orcanos token refused for another account")
    parts = urlsplit(url)
    path_query = parts.path + ("?" + parts.query if parts.query else "")
    data = b"" if body is None else json.dumps(body).encode("utf-8")
    ts = str(int(time.time()))
    sig = hmac_hex("\n".join([method.upper(), path_query, ts, APP_KEY, token,
                              hashlib.sha256(data).hexdigest()]))
    headers = {"Authorization": "Bearer " + token, "X-App-Id": APP_KEY,
               "X-Timestamp": ts, "X-Signature": sig}
    if body is not None:
        headers["Content-Type"] = "application/json"
    return requests.request(method, url, data=data or None, headers=headers, timeout=60)

@app.post("/launch")
def launch():
    origin = request.args.get("account_origin", "")    # in the URL query
    if not origin_allowed(origin):                     # before ANY other use of account_origin
        abort(401)
    token = request.form.get("token", "")              # in the POST body
    ts = request.form.get("timestamp", "")
    sig = request.form.get("signature", "").lower()
    if not origin or not token or not ts.isdigit() or abs(time.time() - int(ts)) > 60:
        abort(401)
    if not hmac.compare_digest(hmac_hex("\n".join([ts, origin, token])), sig):
        abort(401)
    if ACCOUNTS and origin.lower() not in ACCOUNTS:
        abort(403)                                     # account not enabled for this app
    if seen.get(sig, 0) > time.time():                 # replay of the same launch
        abort(401)
    seen[sig] = time.time() + 120
    api_base = origin.rstrip("/") + "/api/v2"
    r = call_orcanos(origin, api_base, token, "POST", "/Json/QW_Login")   # Orcanos confirms the token
    if r.status_code != 200 or not r.json().get("IsSuccess"):
        abort(401)
    ended.discard(token_id(token))                 # relaunch reuses the token: forget an old refusal
    user = r.json()["Data"]["User_details"]["User_name"]
    sessions.pop(request.cookies.get("sid", ""), None)   # new session id on every launch
    sid = secrets.token_urlsafe(32)
    sessions[sid] = {"origin": origin, "api_base": api_base, "token": token, "user": user}   # token + its account, server only
    page = request.args.get("page", "")                # optional hint from Orcanos Query_String
    resp = redirect("/" + page if re.fullmatch(r"[a-z0-9-]{1,40}", page) else "/", code=303)
    resp.set_cookie("sid", sid, httponly=True, secure=True, samesite="Lax")
    return resp

@app.get("/relations/<item_id>")
def relations(item_id):
    sid = request.cookies.get("sid", "")
    s = sessions.get(sid)
    if not s or token_id(s["token"]) in ended:
        sessions.pop(sid, None)
        abort(401)                                     # open the app from Orcanos again
    r = call_orcanos(s["origin"], s["api_base"], s["token"], "GET", "/Json/QW_Get_Object_Relations?ID=" + item_id)
    if r.status_code == 401:
        ended.add(token_id(s["token"]))                # logged out of Orcanos or idle: end the session
        sessions.pop(sid, None)
    return (r.text, r.status_code, {"Content-Type": "application/json"})

@app.get("/session")                               # the front end's status check (section 7a); never extends anything
def session_status():
    s = sessions.get(request.cookies.get("sid", ""))
    if not s or token_id(s["token"]) in ended:
        return ({"detail": "Your Orcanos session has ended. Open the app again from Orcanos."}, 401)
    return {"user": s["user"]}
`````

<a id="file-references-examples-node-express-js"></a>
### File: `references/examples/node_express.js`

`````javascript
const crypto = require('crypto');
const express = require('express');
const cookieParser = require('cookie-parser');

const APP_KEY = process.env.ORCANOS_APP_KEY;             // sent as X-App-Id
const SECRET = process.env.ORCANOS_APP_SECRET;
const ACCOUNTS = new Set((process.env.ORCANOS_ACCOUNTS || '').split(',').map(s => s.trim().toLowerCase()).filter(Boolean));
// account_origin must be on one of these domains or a subdomain (required). Local: add localhost;
// on-premise Orcanos: the customer's own domain.
const ALLOWED_DOMAINS = (process.env.ORCANOS_ALLOWED_DOMAINS || '').trim() || 'orcanos.com,orcanos.ai';
const DOMAINS = ALLOWED_DOMAINS.split(',').map(d => d.trim().toLowerCase().replace(/^\*\./, '').replace(/^\.+|\.+$/g, '')).filter(Boolean);
// scheme://host[:port][/path] only: no user info, query, fragment, backslash or space (one host for every parser)
const ORIGIN_RE = /^https?:\/\/([A-Za-z0-9.-]{1,253})(?::\d{1,5})?(\/[^\s\\?#@]*)?$/;
function originAllowed(origin) {
  const m = ORIGIN_RE.exec(origin);
  const host = m ? m[1].toLowerCase().replace(/\.+$/, '') : '';
  return !!host && DOMAINS.some(d => host === d || host.endsWith('.' + d));
}
const sessions = new Map(), seen = new Map();            // test only: use Redis in production

const hmacHex = msg => crypto.createHmac('sha256', SECRET).update(msg, 'utf8').digest('hex');
const sha256Hex = buf => crypto.createHash('sha256').update(buf).digest('hex');
const now = () => Math.floor(Date.now() / 1000);
const safeEqual = (a, b) => a.length === b.length && crypto.timingSafeEqual(Buffer.from(a), Buffer.from(b));

async function callOrcanos(apiBase, token, method, relative, bodyObj) {
  const url = new URL(apiBase + relative);
  const body = bodyObj === undefined ? Buffer.alloc(0) : Buffer.from(JSON.stringify(bodyObj), 'utf8');
  const ts = String(now());
  const sig = hmacHex([method.toUpperCase(), url.pathname + url.search, ts, APP_KEY, token, sha256Hex(body)].join('\n'));
  const headers = { Authorization: 'Bearer ' + token, 'X-App-Id': APP_KEY, 'X-Timestamp': ts, 'X-Signature': sig };
  if (bodyObj !== undefined) headers['Content-Type'] = 'application/json';
  return fetch(url, { method, headers, body: bodyObj === undefined ? undefined : body });
}

const app = express();
app.use(cookieParser());

// Step 1: the launch (account_origin and page in the query, the rest in the body)
app.post('/launch', express.urlencoded({ extended: false }), async (req, res) => {
  const origin = String(req.query.account_origin || '');
  if (!originAllowed(origin)) return res.sendStatus(401);   // before ANY other use of account_origin
  const { token = '', timestamp = '', signature = '' } = req.body;
  if (!origin || !token || !/^\d+$/.test(timestamp) || Math.abs(now() - Number(timestamp)) > 60)
    return res.sendStatus(401);
  if (!safeEqual(hmacHex([timestamp, origin, token].join('\n')), signature.toLowerCase())) return res.sendStatus(401);
  if (ACCOUNTS.size && !ACCOUNTS.has(origin.toLowerCase())) return res.sendStatus(403);
  if ((seen.get(signature) || 0) > now()) return res.sendStatus(401);   // replay
  seen.set(signature, now() + 120);
  const apiBase = origin.replace(/\/+$/, '') + '/api/v2';
  const r = await callOrcanos(apiBase, token, 'POST', '/Json/QW_Login');   // Orcanos confirms the token
  const login = r.ok ? await r.json() : {};
  if (!login.IsSuccess) return res.sendStatus(401);
  const sid = crypto.randomBytes(32).toString('base64url');
  sessions.set(sid, { apiBase, token, user: login.Data.User_details.User_name });
  const page = String(req.query.page || '');
  res.cookie('sid', sid, { httpOnly: true, secure: true, sameSite: 'lax' });
  res.redirect(303, /^[a-z0-9-]{1,40}$/.test(page) ? '/' + page : '/');
});

// Step 2: an endpoint your React app calls
app.get('/api/relations/:id', async (req, res) => {
  const s = sessions.get(req.cookies.sid);
  if (!s) return res.status(401).json({ message: 'Open the app from Orcanos' });
  const r = await callOrcanos(s.apiBase, s.token, 'GET', '/Json/QW_Get_Object_Relations?ID=' + encodeURIComponent(req.params.id));
  if (r.status === 401) sessions.delete(req.cookies.sid);
  res.status(r.status).type('application/json').send(await r.text());
});

app.listen(3000);
`````

<a id="file-references-examples-dotnet-cs"></a>
### File: `references/examples/dotnet.cs`

`````csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Security.Cryptography;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading.Tasks;

public static class Orcanos
{
    public static readonly string AppKey = Environment.GetEnvironmentVariable("ORCANOS_APP_KEY");   // X-App-Id
    static readonly string Secret = Environment.GetEnvironmentVariable("ORCANOS_APP_SECRET");
    static readonly HttpClient Http = new HttpClient();

    // account_origin must be on one of these domains or a subdomain (required). Local: add localhost;
    // on-premise Orcanos: the customer's own domain.
    static readonly string[] AllowedDomains = LoadAllowedDomains();

    static string[] LoadAllowedDomains()
    {
        string raw = (Environment.GetEnvironmentVariable("ORCANOS_ALLOWED_DOMAINS") ?? "").Trim();
        if (raw.Length == 0) raw = "orcanos.com,orcanos.ai";
        return raw.Split(',').Select(d => d.Trim().ToLowerInvariant())
                  .Select(d => d.StartsWith("*.") ? d.Substring(2) : d)
                  .Select(d => d.Trim('.')).Where(d => d.Length > 0).ToArray();
    }
    // scheme://host[:port][/path] only: no user info, query, fragment, backslash or space (one host for every parser)
    static readonly Regex OriginRe = new Regex(@"^https?://([A-Za-z0-9.-]{1,253})(?::[0-9]{1,5})?(/[^\s\\?#@]*)?\z");

    public static bool OriginAllowed(string accountOrigin)
    {
        Match m = OriginRe.Match(accountOrigin ?? "");
        string host = m.Success ? m.Groups[1].Value.ToLowerInvariant().TrimEnd('.') : "";
        return host.Length > 0 && AllowedDomains.Any(d => host == d || host.EndsWith("." + d, StringComparison.Ordinal));
    }

    static string Hex(byte[] b) { return BitConverter.ToString(b).Replace("-", "").ToLowerInvariant(); }
    public static string HmacHex(string msg)
    {
        using (var h = new HMACSHA256(Encoding.UTF8.GetBytes(Secret)))
            return Hex(h.ComputeHash(Encoding.UTF8.GetBytes(msg)));
    }
    public static string Sha256Hex(byte[] data) { using (var s = SHA256.Create()) return Hex(s.ComputeHash(data)); }
    public static bool FixedTimeEquals(string a, string b)
    {
        if (a == null || b == null || a.Length != b.Length) return false;
        int diff = 0;
        for (int i = 0; i < a.Length; i++) diff |= a[i] ^ b[i];
        return diff == 0;
    }
    public static long Now() { return DateTimeOffset.UtcNow.ToUnixTimeSeconds(); }

    // Step 1: accountOrigin = Request.QueryString["account_origin"]; token / timestamp / signature from the form.
    // Then: account-list check, replay check on the signature, QW_Login, store {apiBase, token} in the session, 303.
    public static bool ValidateLaunch(string accountOrigin, string token, string timestamp, string signature)
    {
        long ts;
        if (!OriginAllowed(accountOrigin)) return false;   // before ANY other use of account_origin
        if (string.IsNullOrEmpty(token)) return false;
        if (!long.TryParse(timestamp, out ts) || Math.Abs(Now() - ts) > 60) return false;
        string expected = HmacHex(string.Join("\n", timestamp, accountOrigin, token));
        return FixedTimeEquals(expected, (signature ?? "").ToLowerInvariant());
    }

    public static string ApiBaseFor(string accountOrigin) { return accountOrigin.TrimEnd('/') + "/api/v2"; }

    // Step 2
    public static async Task<HttpResponseMessage> CallAsync(string apiBase, string token, HttpMethod method,
                                                            string relative, string json = null)
    {
        var uri = new Uri(apiBase + relative);
        byte[] body = json == null ? new byte[0] : Encoding.UTF8.GetBytes(json);
        string ts = Now().ToString();
        string sig = HmacHex(string.Join("\n", method.Method.ToUpperInvariant(), uri.PathAndQuery,
                                         ts, AppKey, token, Sha256Hex(body)));
        var req = new HttpRequestMessage(method, uri);
        req.Headers.Add("Authorization", "Bearer " + token);
        req.Headers.Add("X-App-Id", AppKey);
        req.Headers.Add("X-Timestamp", ts);
        req.Headers.Add("X-Signature", sig);
        if (json != null)
        {
            req.Content = new ByteArrayContent(body);
            req.Content.Headers.ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("application/json");
        }
        return await Http.SendAsync(req);
    }
}

// usage: await Orcanos.CallAsync(Orcanos.ApiBaseFor(origin), token, HttpMethod.Get, "/Json/QW_Get_Object_Relations?ID=30829");
`````

<a id="file-references-examples-java-java"></a>
### File: `references/examples/java.java`

`````java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.net.URI;
import java.net.http.*;
import java.nio.charset.StandardCharsets;
import java.security.*;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.regex.*;

public final class Orcanos {
    static final String APP_KEY = System.getenv("ORCANOS_APP_KEY");        // X-App-Id
    static final String SECRET = System.getenv("ORCANOS_APP_SECRET");
    static final HttpClient HTTP = HttpClient.newHttpClient();
    static final Map<String, Long> SEEN = new ConcurrentHashMap<>();      // test only

    // account_origin must be on one of these domains or a subdomain (required). Local: add localhost;
    // on-premise Orcanos: the customer's own domain.
    static final List<String> ALLOWED_DOMAINS = Arrays.stream(
            Optional.ofNullable(System.getenv("ORCANOS_ALLOWED_DOMAINS")).map(String::trim).filter(s -> !s.isEmpty())
                    .orElse("orcanos.com,orcanos.ai").split(","))
        .map(d -> d.trim().toLowerCase(Locale.ROOT).replaceFirst("^\\*\\.", "").replaceAll("^\\.+|\\.+$", ""))
        .filter(d -> !d.isEmpty()).toList();
    // scheme://host[:port][/path] only: no user info, query, fragment, backslash or space (one host for every parser)
    static final Pattern ORIGIN_RE = Pattern.compile("^https?://([A-Za-z0-9.-]{1,253})(?::[0-9]{1,5})?(/[^\\s\\\\?#@]*)?\\z");

    static boolean originAllowed(String accountOrigin) {
        Matcher m = ORIGIN_RE.matcher(accountOrigin == null ? "" : accountOrigin);
        String host = m.matches() ? m.group(1).toLowerCase(Locale.ROOT).replaceAll("\\.+$", "") : "";
        return !host.isEmpty() && ALLOWED_DOMAINS.stream().anyMatch(d -> host.equals(d) || host.endsWith("." + d));
    }

    static String hmacHex(String msg) throws GeneralSecurityException {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(SECRET.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        return HexFormat.of().formatHex(mac.doFinal(msg.getBytes(StandardCharsets.UTF_8)));
    }
    static String sha256Hex(byte[] data) throws GeneralSecurityException {
        return HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(data));
    }
    static long now() { return System.currentTimeMillis() / 1000; }

    // Step 1: accountOrigin from the query (request.getParameter("account_origin")), the rest from the form
    static boolean validateLaunch(String accountOrigin, String token, String ts, String sig) throws GeneralSecurityException {
        if (!originAllowed(accountOrigin)) return false;   // before ANY other use of account_origin
        if (token == null || token.isEmpty()
                || ts == null || !ts.matches("\\d+")) return false;
        if (Math.abs(now() - Long.parseLong(ts)) > 60) return false;
        String expected = hmacHex(String.join("\n", ts, accountOrigin, token));
        if (sig == null || !MessageDigest.isEqual(expected.getBytes(StandardCharsets.UTF_8),
                sig.toLowerCase().getBytes(StandardCharsets.UTF_8))) return false;
        return SEEN.putIfAbsent(sig.toLowerCase(), now() + 120) == null;   // replay of the same launch
    }

    static String apiBaseFor(String accountOrigin) { return accountOrigin.replaceAll("/+$", "") + "/api/v2"; }

    // Step 2
    static HttpResponse<String> call(String apiBase, String token, String method, String relative, String json) throws Exception {
        URI uri = URI.create(apiBase + relative);
        byte[] body = json == null ? new byte[0] : json.getBytes(StandardCharsets.UTF_8);
        String pathQuery = uri.getRawPath() + (uri.getRawQuery() != null ? "?" + uri.getRawQuery() : "");
        String ts = Long.toString(now());
        String sig = hmacHex(String.join("\n", method.toUpperCase(), pathQuery, ts, APP_KEY, token, sha256Hex(body)));
        HttpRequest.Builder b = HttpRequest.newBuilder(uri)
            .header("Authorization", "Bearer " + token)
            .header("X-App-Id", APP_KEY)
            .header("X-Timestamp", ts)
            .header("X-Signature", sig)
            .method(method.toUpperCase(), json == null ? HttpRequest.BodyPublishers.noBody()
                                                       : HttpRequest.BodyPublishers.ofByteArray(body));
        if (json != null) b.header("Content-Type", "application/json");
        return HTTP.send(b.build(), HttpResponse.BodyHandlers.ofString());
    }
}

// Spring controller for the launch:
// @PostMapping("/launch")
// public ResponseEntity<Void> launch(@RequestParam("account_origin") String origin, @RequestParam String token,
//                                    @RequestParam String timestamp, @RequestParam String signature,
//                                    HttpServletRequest req) throws Exception {
//     if (!Orcanos.validateLaunch(origin, token, timestamp, signature)) return ResponseEntity.status(401).build();
//     String apiBase = Orcanos.apiBaseFor(origin);
//     if (Orcanos.call(apiBase, token, "POST", "/Json/QW_Login", null).statusCode() != 200) return ResponseEntity.status(401).build();
//     req.changeSessionId();
//     req.getSession(true).setAttribute("orcanosToken", token);
//     req.getSession().setAttribute("orcanosApiBase", apiBase);
//     return ResponseEntity.status(303).location(URI.create("/")).build();
// }
// Exclude /launch from Spring Security CSRF protection.
`````

<a id="file-references-examples-php-php"></a>
### File: `references/examples/php.php`

`````php
<?php
$APP_KEY = getenv('ORCANOS_APP_KEY');          // sent as X-App-Id
$SECRET  = getenv('ORCANOS_APP_SECRET');

// account_origin must be on one of these domains or a subdomain (required). Local: add localhost;
// on-premise Orcanos: the customer's own domain.
$ALLOWED_DOMAINS = trim((string)getenv('ORCANOS_ALLOWED_DOMAINS')) ?: 'orcanos.com,orcanos.ai';

function hmac_hex($msg) { global $SECRET; return hash_hmac('sha256', $msg, $SECRET); }

// scheme://host[:port][/path] only: no user info, query, fragment, backslash or space (one host for every parser)
function origin_allowed($origin) {
    global $ALLOWED_DOMAINS;
    if (!preg_match('~^https?://([A-Za-z0-9.-]{1,253})(?::\d{1,5})?(/[^\s\\\\?#@]*)?$~D', $origin, $m)) return false;
    $host = rtrim(strtolower($m[1]), '.');
    if ($host === '') return false;
    foreach (explode(',', $ALLOWED_DOMAINS) as $d) {
        $d = trim(preg_replace('~^\*\.~', '', strtolower(trim($d))), '.');
        if ($d !== '' && ($host === $d || str_ends_with($host, '.' . $d))) return true;
    }
    return false;
}

// Step 2
function call_orcanos($apiBase, $token, $method, $relative, $json = null) {
    global $APP_KEY;
    $url = $apiBase . $relative;
    $p = parse_url($url);
    $pathQuery = $p['path'] . (isset($p['query']) ? '?' . $p['query'] : '');
    $body = $json === null ? '' : $json;
    $ts = (string)time();
    $sig = hmac_hex(implode("\n", [strtoupper($method), $pathQuery, $ts, $APP_KEY, $token, hash('sha256', $body)]));
    $headers = ["Authorization: Bearer $token", "X-App-Id: $APP_KEY", "X-Timestamp: $ts", "X-Signature: $sig"];
    if ($json !== null) $headers[] = 'Content-Type: application/json';
    $ch = curl_init($url);
    curl_setopt_array($ch, [CURLOPT_CUSTOMREQUEST => strtoupper($method), CURLOPT_HTTPHEADER => $headers,
                            CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 60]);
    if ($json !== null) curl_setopt($ch, CURLOPT_POSTFIELDS, $body);
    $res = curl_exec($ch);
    $code = curl_getinfo($ch, CURLINFO_RESPONSE_CODE);
    curl_close($ch);
    return [$code, $res];
}

// Step 1: launch.php, mapped to POST /launch
function handle_launch() {
    $origin = $_GET['account_origin'] ?? '';            // in the URL query
    if (!is_string($origin) || !origin_allowed($origin)) { http_response_code(401); exit; }   // before ANY other use
    $token = $_POST['token'] ?? ''; $ts = $_POST['timestamp'] ?? ''; $sig = strtolower($_POST['signature'] ?? '');
    if ($origin === '' || $token === '' || !ctype_digit($ts) || abs(time() - (int)$ts) > 60) { http_response_code(401); exit; }
    if (!hash_equals(hmac_hex(implode("\n", [$ts, $origin, $token])), $sig)) { http_response_code(401); exit; }
    if (!apcu_add('seen_' . $sig, 1, 120)) { http_response_code(401); exit; }   // replay
    $apiBase = rtrim($origin, '/') . '/api/v2';
    [$code, $res] = call_orcanos($apiBase, $token, 'POST', '/Json/QW_Login');    // Orcanos confirms the token
    $login = json_decode($res ?: '{}', true);
    if ($code !== 200 || empty($login['IsSuccess'])) { http_response_code(401); exit; }
    session_set_cookie_params(['httponly' => true, 'secure' => true, 'samesite' => 'Lax']);
    session_start();
    session_regenerate_id(true);
    $_SESSION['orcanos_token'] = $token;
    $_SESSION['orcanos_api_base'] = $apiBase;
    $page = $_GET['page'] ?? '';
    header('Location: ' . (preg_match('/^[a-z0-9-]{1,40}$/', $page) ? '/' . $page : '/'), true, 303);
    exit;
}

// usage: [$code, $json] = call_orcanos($_SESSION['orcanos_api_base'], $_SESSION['orcanos_token'], 'GET', '/Json/QW_Get_Object_Relations?ID=30829');
`````

<a id="file-references-examples-react-jsx"></a>
### File: `references/examples/react.jsx`

`````jsx
import { useState } from 'react';

// ── Install ONCE, before the first render (e.g. in index.jsx): section 7a ──────────────────────
// A 401 from our own API is held while /session is asked (one shared check). Session gone → the
// page never gets the 401 (no error flash) and the app goes to its sign-in screen with the reason.
// Session alive (or offline) → the page gets its 401 as usual.
const SKIP = ['/session', '/launch'];                 // routes with their own 401 handling
let pending = null;
export function installSessionGuard(onEnded) {
  const inner = window.fetch.bind(window);
  const check = () => pending || (pending = inner('/session', { credentials: 'same-origin' })
    .then(async (r) => (r.status === 401 ? ((await r.json().catch(() => ({}))).detail || 'ended') : ''))
    .catch(() => '')
    .finally(() => setTimeout(() => { pending = null; }, 0)));
  window.fetch = async (input, init) => {
    const resp = await inner(input, init);
    const url = typeof input === 'string' ? input : input.url;
    if (resp.status !== 401 || SKIP.some((p) => url.startsWith(p))) return resp;
    const reason = await check();
    if (!reason) return resp;
    onEnded(reason);                                  // e.g. navigate to the sign-in screen with this text
    return new Promise(() => {});                     // never settles: the page is replaced, nothing flashes
  };
}
// installSessionGuard((reason) => { window.location.assign('/signed-out?why=' + encodeURIComponent(reason)); });

export default function Relations() {
  const [id, setId] = useState('');
  const [result, setResult] = useState(null);

  async function load() {
    const r = await fetch(`/relations/${encodeURIComponent(id)}`, { credentials: 'same-origin' });
    if (!r.ok) { setResult(`Error ${r.status}`); return; }   // a session end never gets here (guard above)
    setResult(JSON.stringify(await r.json(), null, 2));
  }

  return (
    <div>
      <input value={id} onChange={e => setId(e.target.value)} placeholder="Item ID" />
      <button onClick={load}>Get relations</button>
      <pre>{result}</pre>
    </div>
  );
}
`````

<a id="file-scripts-orcanos-sign-py"></a>
### File: `scripts/orcanos_sign.py`

`````python
#!/usr/bin/env python3
"""Compute the Orcanos external-app signatures to compare with your implementation (debugging 401s).

Usage:
  python orcanos_sign.py --selftest
  python orcanos_sign.py launch --secret-env ORCANOS_APP_SECRET --timestamp 1767225600 \
      --origin https://app.orcanos.com/orcanos/ --token TOKEN_abc123
  python orcanos_sign.py api --secret-env ORCANOS_APP_SECRET --method GET \
      --path "/orcanos/api/v2/Json/QW_Get_Object_Relations?ID=30829" --timestamp 1767225600 \
      --app-key external-app-01 --token TOKEN_abc123 [--body-file body.json]

The secret is read from an environment variable, never from the command line (shell history).
Prints the signed string (with the token masked) and the signature.
"""
import argparse
import hashlib
import hmac
import os
import sys

EMPTY_SHA256 = hashlib.sha256(b"").hexdigest()


def sign(secret: str, parts) -> str:
    return hmac.new(secret.encode("utf-8"), "\n".join(parts).encode("utf-8"), hashlib.sha256).hexdigest()


def launch_parts(timestamp, origin, token):
    return [timestamp, origin, token]


def api_parts(method, path, timestamp, app_key, token, body: bytes):
    return [method.upper(), path, timestamp, app_key, token, hashlib.sha256(body).hexdigest()]


def selftest() -> int:
    s, k, t, ts, o = "test-secret-0123456789", "external-app-01", "TOKEN_abc123", "1767225600", "https://app.orcanos.com/orcanos/"
    cases = [
        ("launch", launch_parts(ts, o, t), "bdb4e1f9134ef652fa3116a57a3a7607ea3a3a28e6ee83e50a058d7e08870fa7"),
        ("GET", api_parts("GET", "/orcanos/api/v2/Json/QW_Get_Object_Relations?ID=30829", ts, k, t, b""),
         "6367516e5795abcb063f7f879f4a2eab12020a6d4dcd9725ba944988788c8344"),
        ("POST", api_parts("POST", "/orcanos/api/v2/Json/QW_Add_Object", ts, k, t, b'{"name":"Demo"}'),
         "d56405f34e4e925352bbd4d46b740ea3ed777b568ca05d7f8e426653a76db932"),
        ("QW_Login", api_parts("POST", "/orcanos/api/v2/Json/QW_Login", ts, k, t, b""),
         "e431af7686d6a3120b424aafa00c987820949ae3859d9cea6aa02d583dc68bb9"),
    ]
    ok = True
    for name, parts, expected in cases:
        got = sign(s, parts)
        print(f"{name:9} {'OK  ' if got == expected else 'FAIL'} {got}")
        ok &= got == expected
    return 0 if ok else 1


def main() -> int:
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("kind", nargs="?", choices=["launch", "api"])
    ap.add_argument("--selftest", action="store_true")
    ap.add_argument("--secret-env", default="ORCANOS_APP_SECRET")
    ap.add_argument("--timestamp")
    ap.add_argument("--origin")
    ap.add_argument("--token")
    ap.add_argument("--method", default="GET")
    ap.add_argument("--path")
    ap.add_argument("--app-key")
    ap.add_argument("--body-file")
    a = ap.parse_args()
    if a.selftest or not a.kind:
        return selftest()
    secret = os.environ.get(a.secret_env, "")
    if not secret:
        sys.exit(f"Set the secret in the environment variable {a.secret_env}.")
    if a.kind == "launch":
        parts = launch_parts(a.timestamp, a.origin, a.token)
    else:
        body = open(a.body_file, "rb").read() if a.body_file else b""
        parts = api_parts(a.method, a.path, a.timestamp, a.app_key, a.token, body)
    masked = [p if p != a.token else (a.token[:4] + "..." if a.token else "") for p in parts]
    print("signed string (token masked, \\n between lines):")
    print("\\n".join(masked))
    print("signature:", sign(secret, parts))
    return 0


if __name__ == "__main__":
    sys.exit(main())
`````


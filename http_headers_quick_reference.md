
# HTTP Headers Quick Reference (Pentesting & Web Basics)

This guide summarizes important HTTP headers, what they do, where they appear, and why they matter.

---

# 1. HTTP Message Structure

HTTP messages contain:

Request Line / Status Line  
Headers  
Blank Line  
Body (optional)

Example Request:

GET /index.html HTTP/1.1  
Host: example.com  
User-Agent: Firefox

Example Response:

HTTP/1.1 200 OK  
Content-Type: text/html  

<html>...</html>

---

# 2. Request Headers

## Host
Side: Request  
Purpose: Specifies the domain name of the server.

Example:
Host: example.com

Used for virtual hosting.

---

## User-Agent
Side: Request  
Purpose: Identifies the client (browser or device).

Example:
User-Agent: Mozilla/5.0

---

## Accept
Side: Request  
Purpose: Specifies preferred response content types.

Example:
Accept: text/html  
Accept: application/json

---

## Accept-Encoding
Side: Request  
Purpose: Indicates supported compression.

Example:
Accept-Encoding: gzip, br

---

## Accept-Language
Side: Request  
Purpose: Preferred language for responses.

Example:
Accept-Language: en-US

---

## Authorization
Side: Request  
Purpose: Sends authentication credentials.

Example:
Authorization: Bearer token123  
Authorization: Basic base64(user:pass)

---

## Cookie
Side: Request  
Purpose: Sends cookies stored in the browser.

Example:
Cookie: session=abc123

Used for sessions.

---

## Origin
Side: Request  
Purpose: Indicates where the request originated.

Example:
Origin: https://example.com

Used in CORS validation.

---

## Referer
Side: Request  
Purpose: Indicates previous page URL.

Example:
Referer: https://example.com/page

---

# 3. Response Headers

## Server
Side: Response  
Purpose: Shows server software.

Example:
Server: Apache

---

## Content-Type
Side: Request/Response  
Purpose: Specifies data format.

Example:
Content-Type: application/json

---

## Content-Length
Side: Request/Response  
Purpose: Specifies body size in bytes.

Example:
Content-Length: 348

Important for request parsing.

---

## Content-Encoding
Side: Response  
Purpose: Compression method.

Example:
Content-Encoding: gzip

---

## Content-Disposition
Side: Response  
Purpose: Controls download behavior.

Example:
Content-Disposition: attachment; filename="file.pdf"

---

# 4. Cookie Headers

## Set-Cookie
Side: Response  
Purpose: Creates cookies in browser.

Example:
Set-Cookie: session=abc123; HttpOnly; Secure

Important attributes:

Secure → HTTPS only  
HttpOnly → JavaScript cannot read cookie  
SameSite → Protects against CSRF  
Expires → Cookie expiration time

---

# 5. Caching Headers

## Cache-Control

Example:
Cache-Control: max-age=3600

Common values:

no-cache → validate with server  
no-store → do not cache  
public → cache anywhere  
private → browser cache only  
max-age → cache duration

---

## ETag

Example:
ETag: "abc123"

Used with If-None-Match to check resource version.

---

## Last-Modified

Example:
Last-Modified: Tue, 10 Mar 2026 10:00:00 GMT

Used with If-Modified-Since.

---

## Vary

Example:
Vary: Accept-Encoding

Purpose:
Store different cache versions based on request headers.

---

# 6. Security Headers

## Content-Security-Policy (CSP)

Example:
Content-Security-Policy: default-src 'self'

Protects against XSS.

---

## X-Frame-Options

Example:
X-Frame-Options: DENY

Values:
DENY  
SAMEORIGIN

Prevents clickjacking.

---

## Strict-Transport-Security (HSTS)

Example:
Strict-Transport-Security: max-age=31536000

Forces HTTPS.

---

## X-Content-Type-Options

Example:
X-Content-Type-Options: nosniff

Prevents MIME sniffing.

---

## Referrer-Policy

Example:
Referrer-Policy: strict-origin-when-cross-origin

Controls referrer information.

---

## Permissions-Policy

Example:
Permissions-Policy: camera=(), microphone=()

Controls browser features.

---

# 7. CORS Headers

## Access-Control-Allow-Origin

Example:
Access-Control-Allow-Origin: https://example.com

---

## Access-Control-Allow-Methods

Example:
Access-Control-Allow-Methods: GET, POST

---

## Access-Control-Allow-Headers

Example:
Access-Control-Allow-Headers: Authorization

---

## Access-Control-Allow-Credentials

Example:
Access-Control-Allow-Credentials: true

---

# 8. Fetch Metadata Headers

Headers automatically added by browsers:

Sec-Fetch-Site  
Sec-Fetch-Mode  
Sec-Fetch-Dest  
Sec-Fetch-User

Example:
Sec-Fetch-Site: cross-site

Used to detect cross-site attacks.

---

# 9. Proxy and Connection Headers

## Connection

Example:
Connection: keep-alive

Controls TCP connection behavior.

---

## Proxy-Authorization

Example:
Proxy-Authorization: Basic base64(user:pass)

Used for proxy authentication.

---

# 10. Conditional Headers

If-None-Match → validate ETag  
If-Modified-Since → validate modification date  
If-Match → safe updates  
If-Unmodified-Since → prevent overwrite

---

# Key Idea

HTTP headers are metadata that control authentication, caching, security, resource loading, and communication between client and server.

More detials : https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers


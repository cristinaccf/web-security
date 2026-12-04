# 🌍 Same-Origin Policy & CORS

The Same-Origin Policy (SOP) is a browser security mechanism that restricts how documents and scripts from one origin interact with resources from another origin.

CORS (Cross-Origin Resource Sharing) is a mechanism that allows servers to specify which cross-origin requests browsers may allow JavaScript to access.

## 🧭 Understanding an Origin

An origin consists of three components:

```text
scheme + hostname + port
```

Example:

```text
https://example.com:443
```

| Component | Value |
|---|---|
| Scheme | `https` |
| Hostname | `example.com` |
| Port | `443` |

Two URLs have the same origin only when all three components match.

### Same-Origin Examples

| URL | Same origin as `https://example.com`? |
|---|---|
| `https://example.com/page` | Yes |
| `https://example.com:443/page` | Yes |
| `http://example.com` | No |
| `https://api.example.com` | No |
| `https://example.com:8443` | No |

## 🔒 Same-Origin Policy

SOP restricts scripts from one origin from reading certain resources belonging to another origin.

For example:

```text
https://site-a.com
        |
        | JavaScript request
        v
https://site-b.com
```

The browser applies cross-origin security rules before allowing the script to access the response.

SOP does not block every cross-origin request. Some resources, such as images and scripts, can be embedded cross-origin under specific conditions.

## 🌐 CORS

CORS allows a server to explicitly authorize certain cross-origin requests.

The server uses HTTP response headers to communicate its policy.

### Important CORS Headers

| Header | Description |
|---|---|
| `Access-Control-Allow-Origin` | Specifies permitted origins |
| `Access-Control-Allow-Methods` | Specifies permitted methods |
| `Access-Control-Allow-Headers` | Specifies permitted request headers |
| `Access-Control-Allow-Credentials` | Allows credentials in eligible cross-origin requests |
| `Access-Control-Expose-Headers` | Specifies response headers available to JavaScript |
| `Access-Control-Max-Age` | Controls preflight result caching |

### Example Response

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://trusted.example
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type
```

This allows the specified origin to access the response under the applicable CORS rules.

## ✉️ Preflight Requests

Some cross-origin requests trigger a preflight request.

The browser sends an HTTP `OPTIONS` request to check whether the actual request is permitted.

Example:

```http
OPTIONS /api/data HTTP/1.1
Host: example.com
Origin: https://client.example
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

The server responds with its permitted origins, methods and headers.

## ⚠️ Common CORS Misconfigurations

- Reflecting arbitrary origins in `Access-Control-Allow-Origin`.
- Allowing untrusted origins to access sensitive responses.
- Combining credentialed requests with overly permissive origin validation.
- Trusting origin values without validating them.
- Exposing sensitive response data to unintended origins.

CORS is not an authentication or authorization mechanism. It primarily controls browser access to cross-origin responses.

## 🧠 Important Distinctions

| Concept | Purpose |
|---|---|
| SOP | Restricts cross-origin interactions |
| CORS | Allows controlled cross-origin access |
| CSRF protection | Prevents unauthorized actions using a victim's browser credentials |
| Authentication | Verifies identity |
| Authorization | Checks permissions |

## ⚡ Quick Reference

```http
Origin: https://client.example

Access-Control-Allow-Origin: https://client.example
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type
Access-Control-Allow-Credentials: true
```


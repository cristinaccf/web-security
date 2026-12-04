# 🌐 HTTP & HTTPS

HTTP (Hypertext Transfer Protocol) is the application-layer protocol used for communication between web clients and servers.

HTTPS is HTTP secured using TLS (Transport Layer Security), providing encryption, authentication and integrity.

## 📡 HTTP Request Structure

An HTTP request contains:

1. Request line.
2. Headers.
3. Blank line.
4. Optional body.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

## 📥 HTTP Response Structure

An HTTP response contains:

1. Status line.
2. Headers.
3. Blank line.
4. Optional body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 125

<html>...</html>
```

## 🔑 Common HTTP Methods

| Method | Description |
|---|---|
| `GET` | Retrieves a resource |
| `POST` | Submits data to the server |
| `PUT` | Creates or replaces a resource |
| `PATCH` | Partially modifies a resource |
| `DELETE` | Deletes a resource |
| `HEAD` | Retrieves headers without the response body |
| `OPTIONS` | Describes communication options |
| `TRACE` | Diagnostic method that reflects a request |

## 📊 HTTP Status Codes

| Code | Meaning | Description |
|---|---|---|
| `200` | OK | Request successful |
| `201` | Created | Resource created |
| `204` | No Content | Successful request without response body |
| `301` | Moved Permanently | Permanent redirect |
| `302` | Found | Temporary redirect |
| `304` | Not Modified | Cached resource can be reused |
| `400` | Bad Request | Invalid request |
| `401` | Unauthorized | Authentication required or failed |
| `403` | Forbidden | Access denied |
| `404` | Not Found | Resource not found |
| `405` | Method Not Allowed | HTTP method not supported |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Server-side error |
| `502` | Bad Gateway | Invalid upstream response |
| `503` | Service Unavailable | Server temporarily unavailable |

## 🧾 Important HTTP Headers

### Request Headers

| Header | Description |
|---|---|
| `Host` | Target hostname |
| `User-Agent` | Identifies the client |
| `Accept` | Accepted response formats |
| `Authorization` | Authentication credentials |
| `Cookie` | Sends stored cookies |
| `Origin` | Origin of the request |
| `Referer` | Previous page or referring URL |
| `Content-Type` | Request body format |
| `Content-Length` | Request body size |

### Response Headers

| Header | Description |
|---|---|
| `Server` | Server software information, if disclosed |
| `Content-Type` | Response body format |
| `Set-Cookie` | Sets a cookie |
| `Location` | Redirect destination |
| `Cache-Control` | Caching directives |
| `Strict-Transport-Security` | Enforces HTTPS in supporting browsers |
| `Content-Security-Policy` | Restricts permitted content sources |
| `X-Content-Type-Options` | Helps prevent MIME sniffing |

## 🔐 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No | Yes, using TLS |
| Data integrity | No TLS protection | Protected by TLS |
| Server authentication | No TLS authentication | TLS certificate validation |
| Default port | 80 | 443 |

HTTPS protects data in transit, but does not guarantee that a website itself is trustworthy or free from vulnerabilities.

## 🧠 Important Security Concepts

- **Cleartext traffic:** HTTP traffic can be read by parties able to observe the connection.
- **TLS certificate:** Used to authenticate the server's identity and establish secure communication.
- **Mixed content:** An HTTPS page loads some resources over insecure HTTP.
- **HTTP request smuggling:** Exploits discrepancies in how intermediaries and servers interpret HTTP request boundaries.
- **Host header attacks:** Abuse applications that trust unvalidated Host header values.

## ⚡ Quick Reference

```text
GET / HTTP/1.1
Host: example.com

POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

301 = Permanent redirect
302 = Temporary redirect
401 = Authentication required
403 = Forbidden
404 = Not found
500 = Internal server error
```


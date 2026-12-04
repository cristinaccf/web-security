# ⚡ Cross-Site Scripting (XSS)

Cross-Site Scripting (XSS) is a web vulnerability that occurs when an application includes untrusted data in a page without correctly handling it for the output context.

It can allow malicious JavaScript to execute in another user's browser under the security context of the vulnerable website.

## 🔍 Types of XSS

| Type | Description |
|---|---|
| Reflected XSS | Input is immediately included in the server response |
| Stored XSS | Malicious input is stored and later displayed to users |
| DOM-based XSS | Client-side JavaScript introduces unsafe data into the DOM |

## 1. Reflected XSS

The injected input is returned in the server response.

Typical flow:

```text
Attacker-controlled input
        |
        v
Victim opens crafted URL
        |
        v
Server reflects input
        |
        v
Browser processes unsafe output
```

## 2. Stored XSS

The malicious input is stored by the application and later displayed to other users.

Typical locations:

- Comments.
- User profiles.
- Forum posts.
- Product reviews.
- Messages.

## 3. DOM-based XSS

The vulnerability occurs in client-side JavaScript when untrusted data reaches an unsafe DOM operation.

Examples of potentially dangerous sinks:

```javascript
element.innerHTML = userInput;
document.write(userInput);
```

Safer alternatives include:

```javascript
element.textContent = userInput;
```

The correct approach depends on the intended output context.

## ⚠️ Potential Impact

- Unauthorized actions performed in a victim's browser.
- Exposure of sensitive information accessible to the page.
- Manipulation of page content.
- Phishing and deceptive interfaces.
- Abuse of authenticated sessions.

`HttpOnly` cookies reduce the ability of JavaScript to read those cookies, but they do not prevent all consequences of XSS.

## 🛡️ Prevention

- Apply context-aware output encoding.
- Avoid unsafe DOM APIs.
- Sanitize HTML when user-supplied HTML must be supported.
- Use a restrictive Content Security Policy (CSP).
- Use secure templating systems with automatic escaping.
- Validate input according to application requirements.

Input validation alone does not prevent XSS.

## 🧠 Important Distinctions

| Type | Storage | Execution |
|---|---|---|
| Reflected | Not normally stored | Response to a request |
| Stored | Persisted by application | When affected content is viewed |
| DOM-based | Not necessarily stored | Through client-side DOM operations |

## ⚡ Quick Reference

```text
Reflected XSS = Input reflected in response
Stored XSS    = Input stored and displayed later
DOM XSS       = Unsafe client-side DOM manipulation

innerHTML    = Potentially unsafe sink
document.write() = Potentially unsafe sink
textContent  = Safer text insertion
CSP          = Additional browser-side security layer
```

## 🔗 Resources

- [PortSwigger - Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP - XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN - Cross-Site Scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

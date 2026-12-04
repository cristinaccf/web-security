# 🔐 Authentication & Authorization

Authentication and authorization are two fundamental concepts in application security.

Although they are related, they solve different problems:

- **Authentication:** Determines who a user is.
- **Authorization:** Determines what an authenticated user is allowed to do.

## 🪪 Authentication

Authentication verifies a user's identity.

Common authentication factors:

| Factor | Example |
|---|---|
| Something you know | Password or PIN |
| Something you have | Hardware security key or authenticator |
| Something you are | Fingerprint or facial recognition |

### Common Authentication Methods

- Username and password.
- Multi-Factor Authentication (MFA).
- One-Time Passwords (OTP).
- Security keys.
- Client certificates.
- Single Sign-On (SSO).

### Authentication Protocols

| Protocol | Description |
|---|---|
| HTTP Basic | Credentials sent using Base64 encoding |
| Form-based | Credentials submitted through a login form |
| OAuth 2.0 | Authorization framework for delegated access |
| OpenID Connect | Identity layer built on OAuth 2.0 |
| SAML | XML-based identity federation standard |

**Important:** Base64 is encoding, not encryption. HTTP Basic authentication must be protected by HTTPS.

## 🛂 Authorization

Authorization determines which resources and operations a user can access.

Example:

| Role | Permissions |
|---|---|
| Guest | View public pages |
| User | View and modify own profile |
| Moderator | Manage certain user content |
| Administrator | Manage application settings and users |

### Common Access Control Models

| Model | Description |
|---|---|
| DAC | Discretionary Access Control |
| MAC | Mandatory Access Control |
| RBAC | Role-Based Access Control |
| ABAC | Attribute-Based Access Control |

## ⚠️ Common Vulnerabilities

### 1. Broken Authentication

Weak authentication mechanisms allow attackers to compromise user accounts.

Examples:
- Weak password policies.
- Missing MFA where appropriate.
- Insecure password recovery.
- Brute-force protection weaknesses.

### 2. Broken Access Control

Users can access resources or perform actions they should not be allowed to.

Examples:
- Accessing another user's account.
- Modifying administrative settings as a normal user.
- Accessing restricted API endpoints.

### 3. IDOR

Insecure Direct Object Reference occurs when an application uses a user-controlled identifier without properly checking authorization.

Example:

```text
/account?id=1001
/account?id=1002
```

Changing an identifier must not grant access to another user's information.

### 4. Privilege Escalation

A user obtains permissions beyond those intended.

| Type | Description |
|---|---|
| Horizontal | Access to another user with similar privileges |
| Vertical | Access to higher privileges |

## 🛡️ Security Best Practices

- Use secure password hashing algorithms such as Argon2id.
- Implement MFA where appropriate.
- Apply rate limiting to authentication endpoints.
- Use secure session management.
- Enforce authorization on the server side.
- Apply least privilege.
- Validate ownership of requested resources.
- Avoid relying on hidden buttons or client-side restrictions.

## ⚡ Quick Reference

```text
Authentication = Who are you?
Authorization  = What can you do?

RBAC = Role-Based Access Control
ABAC = Attribute-Based Access Control
MFA  = Multi-Factor Authentication
SSO  = Single Sign-On
IDOR = Insecure Direct Object Reference
```

🔗 Resources

OWASP Authentication Cheat Sheet

OWASP Authorization Cheat Sheet

OWASP Top 10 - Broken Access Control

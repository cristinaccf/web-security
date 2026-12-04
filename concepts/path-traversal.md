# 📂 Path Traversal

Path Traversal (also known as Directory Traversal) is a vulnerability that occurs when an application allows users to access files or directories outside the intended directory.

It usually happens when user-controlled input is used to construct file paths without proper validation.

## 🧠 How It Works

Imagine a web application that allows users to download files:

```text
https://example.com/download?file=report.pdf
```

The application may internally construct a path:

```text
/var/www/files/report.pdf
```

If the application does not properly validate the requested filename, an attacker may manipulate the path to access files outside the intended directory.

## 🔑 Directory Traversal Sequences

The most common traversal sequence is:

```text
../
```

It moves one directory level up.

Other variations:

| Sequence | Description |
|---|---|
| `../` | Move one directory up |
| `../../` | Move two directories up |
| `../../../` | Move three directories up |
| `..\` | Windows directory traversal |
| `..%2f` | URL-encoded traversal |
| `%2e%2e%2f` | URL-encoded `../` |
| `%2e%2e%5c` | URL-encoded `..\` |
| `%252e%252e%252f` | Double URL-encoded traversal |

## 🧪 Example

Suppose an application uses:

```text
/download?file=report.pdf
```

The application expects files inside:

```text
/var/www/files/
```

A vulnerable implementation may allow a relative path such as:

```text
../../some-directory/file.txt
```

This can cause the application to resolve a file outside its intended directory.

The exact result depends on the application's path handling and filesystem permissions.

## 🔍 Common Targets in Security Testing

During an authorized assessment, testers may check whether an application exposes files such as:

| File | Purpose |
|---|---|
| `/etc/passwd` | Linux account information |
| `/etc/hostname` | Linux hostname |
| `/etc/hosts` | Local hostname mappings |
| `C:\Windows\win.ini` | Windows configuration file |
| Application configuration files | May contain sensitive settings |

The existence of a file does not mean the web application can read it.

## ⚠️ Common Vulnerable Parameters

Path Traversal may appear in parameters related to:

```text
file=
path=
page=
document=
template=
download=
folder=
filename=
```

Example URL:

```text
https://example.com/view?file=report.pdf
```

## 🔎 Indicators of Path Traversal

- Unexpected file contents in HTTP responses.
- Application errors involving file paths.
- Different responses when relative paths are modified.
- Access to files outside the intended directory.
- Inconsistent path validation or normalization.

## 🛡️ Prevention

- Avoid constructing filesystem paths directly from user input.
- Use allowlists of permitted files.
- Canonicalize paths before validating them.
- Verify that resolved paths remain inside the intended directory.
- Apply least-privilege filesystem permissions.
- Avoid exposing detailed filesystem errors.
- Use secure file identifiers instead of accepting arbitrary paths.

## 🧠 Path Traversal vs LFI

| Vulnerability | Description |
|---|---|
| Path Traversal | Accesses files outside the intended directory |
| LFI | Causes an application to include a local file |
| RFI | Causes an application to include a remote file |

Path Traversal and LFI can overlap, but they are not the same vulnerability.

## ⚡ Quick Reference

```text
../              Move one directory up
../../           Move two directories up
..\              Windows traversal
%2e%2e%2f        URL-encoded ../
%252e%252e%252f  Double URL-encoded ../

Common parameters:
file=
path=
page=
document=
template=
download=
filename=
```

## 🔗 Resources

- [PortSwigger - Directory Traversal](https://portswigger.net/web-security/file-path-traversal)
- [OWASP - Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

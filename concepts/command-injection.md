# 💻 Command Injection

Command Injection is a vulnerability that occurs when an application executes operating system commands using untrusted user input without properly separating data from commands.

An attacker may manipulate the input to execute unintended commands on the server.

## 🧠 How It Works

Imagine a web application that allows users to check the availability of a host.

The application executes an operating system command using user input:

```bash
ping -c 1 USER_INPUT
```

If the application constructs the command unsafely, user input may alter the command being executed.

The root cause is the unsafe use of operating system command execution functions.

## 🔑 Common Command Separators

Different shells support different operators for combining commands.

| Operator | Description |
|---|---|
| `;` | Executes commands sequentially |
| `&&` | Executes the next command if the previous succeeds |
| `||` | Executes the next command if the previous fails |
| `|` | Pipes output into another command |
| `&` | Runs a command in the background in common Unix shells |
| `$(...)` | Command substitution |
| `` `...` `` | Command substitution using backticks |

These operators have different meanings depending on the shell and execution context.

## 🧪 Example

Suppose an application executes:

```bash
ping -c 1 USER_INPUT
```

The application intends to execute a single ping command.

If user input is inserted directly into a shell command, shell metacharacters may change how the command is interpreted.

This can lead to the execution of unintended operating system commands.

## 🔍 Types of Command Injection

| Type | Description |
|---|---|
| Direct Command Injection | Command output is returned in the application response |
| Blind Command Injection | Command executes, but output is not directly displayed |
| Time-based Injection | Execution is inferred through response delays |
| Out-of-band Injection | Results are communicated through a separate channel |

### 1. Direct Command Injection

The application returns command output directly in the HTTP response.

### 2. Blind Command Injection

The command executes, but the application does not display its output.

The existence of the vulnerability must be inferred through other observable behavior.

### 3. Time-based Command Injection

The application response time changes depending on whether an injected command executes.

### 4. Out-of-band Command Injection

The application causes an external interaction that can be observed through a separate channel.

## 🔑 Commonly Affected Input Fields

Command Injection can appear in application features that interact with operating system utilities:

- Ping or network diagnostic tools.
- DNS lookup functionality.
- File conversion utilities.
- Backup operations.
- Image processing.
- System administration interfaces.
- Custom scripts executed by web applications.

## ⚠️ Potential Impact

Depending on the privileges of the web application process, Command Injection may allow:

- Execution of arbitrary operating system commands.
- Access to files readable by the application.
- Exposure of environment variables.
- Access to internal services.
- Modification or deletion of accessible files.
- Further compromise of the server.

## 🛡️ Prevention

- Avoid executing operating system commands when a library or API can perform the same operation.
- Use safe process execution functions.
- Pass arguments separately instead of constructing shell command strings.
- Validate input using strict allowlists.
- Apply least-privilege permissions.
- Avoid running web applications as privileged users.
- Restrict access to sensitive resources.
- Log and monitor suspicious command execution.

Input validation alone does not eliminate the underlying risk of unsafe shell execution.

## 🧠 Command Injection vs Code Injection

| Vulnerability | Description |
|---|---|
| Command Injection | Executes unintended operating system commands |
| Code Injection | Executes unintended code in an application's runtime |
| SQL Injection | Manipulates database queries |
| XSS | Executes unintended scripts in a user's browser |

## ⚡ Quick Reference

```text
;       Command separator
&&      Execute next command if previous succeeds
||      Execute next command if previous fails
|       Pipe output
&       Background execution
$(...)  Command substitution
`...`   Command substitution
```

## 🔗 Resources

- [PortSwigger - OS Command Injection](https://portswigger.net/web-security/os-command-injection)
- [OWASP - OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

# 🔍 JavaScript Obfuscation Cheat Sheet

A practical reference for identifying, understanding, and deobfuscating JavaScript code.

## 1. 🧩 What Is JavaScript Obfuscation?

JavaScript obfuscation is the process of transforming source code to make it harder to read and understand while preserving its functionality.

It is commonly used to:
- Hide application logic.
- Make reverse engineering more difficult.
- Conceal strings, URLs, and function names.
- Protect intellectual property.
- Make malicious scripts harder to analyze.

**Important:** Obfuscation is not encryption. The browser still needs to interpret and execute the JavaScript code.

## 2. 🔐 Common Obfuscation Techniques

### Minification

Removes unnecessary whitespace, comments, and line breaks.

Original:

```javascript
function greet(name) {
    return "Hello " + name;
}
```

Minified:

```javascript
function greet(n){return"Hello "+n}
```

Minification reduces file size but does not necessarily hide the underlying logic.

### Variable Renaming

Replaces meaningful variable and function names with short or meaningless identifiers.

Original:

```javascript
var username = "admin";
var password = "secret";
```

Obfuscated:

```javascript
var _0x12ab = "admin";
var _0x34cd = "secret";
```

### String Encoding

Strings are encoded so they are not immediately readable.

```javascript
var message = atob("SGVsbG8gV29ybGQ=");
console.log(message);
```

Output:

```text
Hello World
```

Common encoding methods:
- Base64
- Hexadecimal
- Unicode escape sequences
- URL encoding

### String Arrays

Strings are stored in an array and accessed through indexes.

```javascript
var strings = ["Hello", "World", "admin"];

console.log(strings[0]);
console.log(strings[2]);
```

Obfuscated scripts may use additional functions to retrieve or rearrange these values.

### Control Flow Flattening

Transforms normal program flow into a more complicated structure, often using loops and switch statements.

Normal:

```javascript
function calculate() {
    var x = 10;
    var y = 20;
    return x + y;
}
```

Obfuscated:

```javascript
function calculate() {
    var state = 0;
    var result;

    while (true) {
        switch (state) {
            case 0:
                result = 10;
                state = 1;
                break;

            case 1:
                result += 20;
                state = 2;
                break;

            case 2:
                return result;
        }
    }
}
```

The logic is preserved, but the execution flow becomes harder to follow.

## 3. ⚙️ Common JavaScript Functions to Recognize

| Function | Purpose |
|---|---|
| `eval()` | Executes a string as JavaScript code |
| `atob()` | Decodes Base64 |
| `btoa()` | Encodes a string into Base64 |
| `String.fromCharCode()` | Converts character codes into a string |
| `charCodeAt()` | Returns the character code at an index |
| `parseInt()` | Parses a string into an integer |
| `decodeURIComponent()` | Decodes URL-encoded components |
| `unescape()` | Decodes legacy escape sequences |
| `Function()` | Creates a function from a string |
| `join()` | Combines array elements into a string |
| `split()` | Splits a string into an array |
| `reverse()` | Reverses an array or string representation |

### Character Code Conversion

```javascript
String.fromCharCode(72, 101, 108, 108, 111);
```

Output:

```text
Hello
```

Reverse operation:

```javascript
"Hello".split("").map(c => c.charCodeAt(0));
```

### Base64 Decoding

```javascript
atob("SGVsbG8=");
```

Output:

```text
Hello
```

### URL Decoding

```javascript
decodeURIComponent("Hello%20World");
```

Output:

```text
Hello World
```

## 4. 🧪 JavaScript Execution Patterns

Obfuscated JavaScript sometimes reconstructs code dynamically.

### eval()

```javascript
var code = "console.log('Hello')";
eval(code);
```

The string is interpreted as JavaScript.

### Function Constructor

```javascript
var code = "return 10 + 20";
var result = new Function(code)();

console.log(result);
```

Output:

```text
30
```

**Analysis tip:** When you encounter `eval()` or `Function()`, inspect the string being passed to them. It may contain the actual application logic after decoding.

Avoid executing unknown code directly. Decode and inspect it first.

## 5. 🔬 Deobfuscation Workflow

A practical workflow for analyzing an obfuscated JavaScript file:

1. Identify whether the code is minified, encoded, or structurally obfuscated.
2. Beautify the source code to restore readable formatting.
3. Identify suspicious functions such as `eval()`, `atob()`, and `String.fromCharCode()`.
4. Decode encoded strings.
5. Rename variables manually when their purpose becomes clear.
6. Simplify complicated expressions.
7. Trace function calls and understand the execution flow.
8. Inspect dynamically generated code before execution.

### Browser Developer Tools

| Tool | Purpose |
|---|---|
| Sources | Inspect JavaScript files |
| Pretty Print `{}` | Format minified JavaScript |
| Console | Execute small analysis expressions |
| Network | Inspect JavaScript requests and responses |
| Debugger | Set breakpoints and follow execution |
| Search | Find strings and function references |

## 6. 🛠️ Useful Tools

### JavaScript Beautifiers

- [JS Beautifier](https://beautifier.io/) - Formats minified JavaScript.
- [Prettier Playground](https://prettier.io/playground/) - Formats JavaScript source code.

### Deobfuscation Tools

- [de4js](https://lelinhtinh.github.io/de4js/) - Deobfuscation tool supporting several JavaScript encoding and obfuscation techniques.
- [CyberChef](https://gchq.github.io/CyberChef/) - Useful for decoding Base64, hexadecimal, URL encoding, and other transformations.

### Command-Line Tools

```bash
# Format JavaScript with js-beautify
js-beautify script.js -o script_formatted.js

# Display JavaScript source
cat script.js

# Search for interesting functions
grep -nE 'eval|atob|btoa|fromCharCode|Function' script.js

# Search for URLs
grep -Eo 'https?://[^" ]+' script.js
```

## 7. 📌 Quick Reference

| Pattern | What to investigate |
|---|---|
| `eval()` | Dynamically executed code |
| `atob()` | Base64-encoded strings |
| `String.fromCharCode()` | Character code conversion |
| `\x48\x65\x6c\x6c\x6f` | Hexadecimal escapes |
| `\u0048\u0065\u006c\u006c\u006f` | Unicode escapes |
| `_0x...` | Potentially obfuscated identifiers |
| `new Function()` | Dynamically constructed functions |
| Large string arrays | Encoded or hidden strings |
| `while` + `switch` | Possible control flow flattening |

## 8. 🛡️ Security Considerations

- Obfuscation does not protect secrets embedded in client-side JavaScript.
- API keys and sensitive credentials should never be exposed in frontend code.
- Client-side validation must not replace server-side validation.
- Obfuscated code should be analyzed carefully before execution.
- Obfuscation is not inherently malicious, but it can also be used to conceal malicious behavior.

## 📚 References

- [Hack The Box - JavaScript Deobfuscation](https://academy.hackthebox.com/)
- [MDN - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [OWASP - Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [de4js](https://lelinhtinh.github.io/de4js/)
- [CyberChef](https://gchq.github.io/CyberChef/)
- Client-side validation must not replace server-side validation.
- Obfuscated code should be analyzed carefully before execution.
- Obfuscation is not inherently malicious, but it can also be used to conceal malicious behavior.

## References

- [Hack The Box - JavaScript Deobfuscation](https://academy.hackthebox.com/)
- [MDN - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [OWASP - Testing for Client-side JavaScript](https://owasp.org/www-project-web-security-testing-guide/)
- [de4js](https://lelinhtinh.github.io/de4js/)
- [CyberChef](https://gchq.github.io/CyberChef/)

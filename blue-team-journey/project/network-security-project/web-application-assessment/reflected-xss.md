# Reflected Cross-Site Scripting (XSS) Investigation

## 1. Objective
To investigate whether the AtlasNews web application safely handles user input submitted through its search functionality.

## 2. Target Details

- Application: AtlasNews
- Service: HTTP
- Port: 8080
- Input Parameter: `q`
- Vulnerability Type: Reflected Cross-Site Scripting (XSS)

## 3. Tools Used

- Kali Linux
- Firefox
- cURL
- TryHackMe

## 4. Testing Methodology

### Step 1: Normal Input Testing

Submitted a normal text value through the search parameter to observe how the application reflected user input.

### Step 2: HTML Injection Testing

Test input:

```html
<b>BlueTeamTest</b>
```

Observation:

The search input field escaped the HTML tags, but the separate reflection section rendered the submitted tags as HTML.

### Step 3: JavaScript Execution Testing

A harmless JavaScript test payload was submitted through the search parameter.

Observation:

A browser alert displaying `1` appeared, confirming JavaScript execution in the reflected response.

## 5. Findings

- User input was reflected in the HTTP response.
- HTML tags were not escaped in the reflection section.
- JavaScript execution was successfully demonstrated.
- The search parameter `q` was affected.

## 6. Security Impact

An attacker could potentially craft a malicious URL and trick another user into opening it. JavaScript could then execute within the context of the vulnerable application.

## 7. Recommended Mitigations

- Apply context-aware output encoding.
- Safely handle user-supplied input.
- Avoid inserting untrusted input directly into HTML.
- Implement an appropriate Content Security Policy (CSP) as an additional security layer.

## 8. Evidence

See the screenshots stored in:

`screenshots/findings/`

## 9. Conclusion

The investigation confirmed a Reflected Cross-Site Scripting vulnerability in the AtlasNews search functionality because submitted input could execute JavaScript in the browser.

**Status: Confirmed**
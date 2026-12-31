# Stored Cross-Site Scripting (XSS) Investigation

## 1. Objective

To investigate whether the AtlasNews Guestbook safely handles user-submitted messages and prevents malicious HTML or JavaScript from executing when messages are displayed.

## 2. Target Details

- Application: AtlasNews
- Service: HTTP
- Port: 8080
- Affected Feature: Guestbook
- Input Fields: Name and Message
- Vulnerability Type: Stored Cross-Site Scripting (XSS)

## 3. Tools Used

- Kali Linux
- Firefox
- TryHackMe
- HTML and JavaScript test inputs

## 4. Testing Methodology

### Step 1: Normal Message Submission

Submitted a normal guestbook message.

**Observation:** The application accepted and displayed the submitted message.

### Step 2: HTML Injection Testing

Test input:

```html
<b>StoredTest</b>
```

**Observation:** The application rendered the submitted HTML tags as bold text instead of displaying them as plain text.

### Step 3: JavaScript Execution Testing

Submitted a harmless JavaScript test payload through the Guestbook message field.

**Observation:** A browser alert displaying `1` appeared when the submitted content was rendered.

This demonstrated JavaScript execution through the Guestbook feature.

## 5. Findings

- The Guestbook accepted user-submitted content.
- HTML tags were rendered by the browser.
- JavaScript execution was successfully demonstrated.
- The affected feature was the Guestbook message section.

## 6. Security Impact

If malicious content is stored and subsequently displayed to other users, it could execute JavaScript in their browsers under the application's origin.

**Note:** The application indicates that messages are stored in session memory. Persistence across separate sessions has not been established.

## 7. Recommended Mitigations

- Apply context-aware output encoding to user-submitted messages.
- Sanitize HTML if HTML content is intentionally allowed.
- Validate user input on the server side.
- Avoid rendering untrusted content as executable HTML.
- Implement Content Security Policy (CSP) as an additional security control.

## 8. Evidence

Screenshots are stored in:

`screenshots/findings/`

## 9. Conclusion

The investigation demonstrated JavaScript execution through the AtlasNews Guestbook feature when submitted content was rendered.

**Status: Confirmed in the tested session.**
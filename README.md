# OWASP-Juice-Shop--TryHackMe--Cybersecurity-Learning-Journey

I completed OWASP Juice Shop room on TryHackMe! This room uses the Juice Shop vulnerable web application to learn how to identify and exploit common web application vulnerabilities.

# 🍹 Walkthrough

> A comprehensive walkthrough documenting my completion of the **OWASP Juice Shop** room on **TryHackMe**. This room introduces some of the most common web application vulnerabilities using a deliberately insecure application based on the OWASP Top 10.

---

# Overview

This repository documents my completion of the **OWASP Juice Shop** room on **TryHackMe**.

OWASP Juice Shop is one of the most popular intentionally vulnerable web applications available for learning modern web application security. It provides hands-on experience with common vulnerabilities that security professionals encounter during penetration testing and bug bounty assessments.

Throughout this room, I explored several authentication weaknesses, broken access control issues, client-side security flaws, and Cross-Site Scripting (XSS) vulnerabilities while using professional tools such as **Burp Suite** and browser developer tools.

---

# Room Information

| Item | Details |
|------|---------|
| Platform | TryHackMe |
| Room | OWASP Juice Shop |
| Category | Web Application Security |
| Difficulty | Easy |
| Focus | OWASP Top 10 |
| Environment | Browser + Burp Suite |
| Skills Learned | Web Exploitation, Authentication Testing, XSS, Access Control, Burp Suite |

---

# Learning Objectives

During this room I learned how to:

- Analyze modern web applications
- Intercept HTTP requests
- Use Burp Suite Intruder
- Perform password attacks
- Discover hidden functionality
- Exploit DOM-based XSS
- Exploit Persistent XSS
- Understand client-side security weaknesses
- Analyze JavaScript source code
- Enumerate hidden endpoints

---

# Tools Used

- Burp Suite Community Edition
- Firefox Developer Tools
- Browser Debugger
- Burp Intruder
- HTTP Proxy
- Web Browser

---

# Skills Practiced

- HTTP Request Analysis
- Authentication Testing
- Password Brute Forcing
- JavaScript Analysis
- Client-side Enumeration
- DOM Analysis
- XSS Discovery
- Stored XSS
- Burp Suite Intruder
- Browser Developer Tools

---

# Room Tasks

---

# Task 1 — Introduction

The room introduces **OWASP Juice Shop**, an intentionally vulnerable online shopping application that contains dozens of realistic web vulnerabilities.

The objective is to discover and exploit these vulnerabilities in a safe learning environment.

---

# Task 2 — Exploring the Application

The first step involved familiarizing myself with:

- Homepage
- Login page
- Product pages
- Search functionality
- User profile
- Shopping basket

This provided an understanding of how the application communicates with the backend.

---

# Task 3 — Basic Reconnaissance

During reconnaissance I learned to identify:

- Application routes
- API requests
- Client-side JavaScript
- Authentication flow
- Available features

Reconnaissance is one of the most important phases during penetration testing because understanding the application significantly improves later exploitation.

---

# Task 4 — Who Broke My Lock?!

## Objective

Recover the administrator password through a password attack.

---

## Vulnerability

Weak Password

The application uses a password that exists inside common password lists.

---

## Methodology

### Step 1

Intercept the login request using Burp Suite.

Example request:

```http
POST /rest/user/login
```

Request body:

```json
{
    "email":"admin@juice-sh.op",
    "password":"password"
}
```

---

### Step 2

Send the request to Burp Intruder.

Attack Type:

```
Sniper
```

---

### Step 3

Highlight only the password value.

Example:

```
{
"email":"admin@juice-sh.op",
"password":"§§"
}
```

---

### Step 4

Load a password list.

Example:

```
2020-200_most_used_passwords.txt
```

---

### Step 5

Start the attack.

Burp automatically replaces the payload position with every password from the list.

---

### Step 6

Observe the responses.

Most responses returned:

```
401 Unauthorized
```

Eventually one response returned:

```
200 OK
```

This identified the correct password.

---

## Password Found

```
admin123
```

---

## Skills Learned

- Burp Intruder
- Password Spraying
- Dictionary Attacks
- HTTP Authentication
- Login Analysis

---

# Task 5 — Login as Administrator

After discovering the administrator credentials I successfully authenticated as:

```
admin@juice-sh.op
```

This unlocked administrator-only functionality inside the application.

---

# Task 6 — Hidden Administration Page

## Objective

Discover an administration panel that is hidden from normal users.

---

## Methodology

### Step 1

Open Firefox Developer Tools.

Navigate to:

```
Debugger
```

---

### Step 2

Reload the application.

Locate:

```
main-es2015.js
```

---

### Step 3

Beautify the JavaScript.

This makes the compressed code readable.

---

### Step 4

Search for:

```
admin
```

Eventually the following route appears:

```
path: administration
```

---

### Step 5

Identify the hidden route.

```
#/administration
```

---

### Step 6

Login as Administrator.

Only administrator accounts are authorized to access this hidden page.

---

## Security Issue

Hidden functionality should never rely solely on the client.

Sensitive routes should not be exposed inside downloadable JavaScript files.

Proper authorization checks must always be enforced server-side.

---

## Skills Learned

- JavaScript Analysis
- Client-side Enumeration
- Hidden Endpoint Discovery
- Browser Developer Tools

---

# Task 7 — DOM XSS

## Objective

Trigger a DOM-Based Cross-Site Scripting vulnerability.

---

## Payload

```html
<iframe src="javascript:alert(`xss`)">
```

---

## Injection Point

Search bar.

---

## Result

The browser executes JavaScript immediately.

```
alert("xss")
```

appears.

---

## Why it Works

The application reflects user input directly into the DOM without proper sanitization.

Instead of safely rendering the search term, it interprets it as HTML.

---

## Vulnerability Type

DOM-Based Cross-Site Scripting

---

## Skills Learned

- DOM Manipulation
- HTML Injection
- JavaScript Injection
- Browser Rendering
- XSS Detection

---

# Task 8 — Persistent XSS

## Objective

Exploit a Stored XSS vulnerability.

---

## Target

Administrator Profile

Specifically:

```
Last Login IP
```

---

## Methodology

### Step 1

Enable Burp Intercept.

---

### Step 2

Logout.

Burp captures the logout request.

---

### Step 3

Modify the request headers.

Add:

```
True-Client-IP
```

Value:

```html
<iframe src="javascript:alert(`xss`)">
```

---

### Step 4

Forward the request.

---

### Step 5

Login again.

---

### Step 6

Navigate to:

```
Last Login IP
```

---

## Result

The malicious payload is stored.

When the page loads, the browser executes:

```
alert("xss")
```

---

## Why It Works

The application stores the supplied HTTP header.

Later it displays this value without sanitizing it.

Since the browser interprets it as HTML, JavaScript executes.

---

## Vulnerability

Persistent (Stored) Cross-Site Scripting

---

## Skills Learned

- Stored XSS
- HTTP Header Injection
- Burp Suite Proxy
- Request Modification
- Session Analysis

---

# Vulnerabilities Explored

- Weak Passwords
- Broken Authentication
- Hidden Client-side Functionality
- DOM-Based XSS
- Stored XSS
- Client-side Information Disclosure

---

# OWASP Top 10 Mapping

| Vulnerability | OWASP Category |
|---------------|----------------|
| Weak Authentication | A07 – Identification and Authentication Failures |
| Hidden Admin Route | A01 – Broken Access Control |
| DOM XSS | A03 – Injection |
| Persistent XSS | A03 – Injection |
| Client-side Route Disclosure | A05 – Security Misconfiguration |

---

# Burp Suite Features Used

- Proxy
- Intercept
- HTTP History
- Intruder
- Payload Lists
- Response Comparison

---

# Browser Features Used

- Developer Tools
- Debugger
- Network Tab
- JavaScript Beautifier
- Source Search

---

# Key Takeaways

- Client-side JavaScript should never expose sensitive functionality.
- Hidden routes can often be discovered by inspecting JavaScript files.
- Password attacks remain effective against weak credentials.
- Burp Suite greatly simplifies authentication testing.
- DOM XSS occurs entirely within the browser.
- Stored XSS is significantly more dangerous because payloads persist.
- User-controlled HTTP headers should always be sanitized.
- Proper server-side validation and output encoding are essential for secure web applications.

---

# Skills Reinforced

- Web Application Security
- Burp Suite
- Intruder
- Authentication Testing
- Password Attacks
- Dictionary Attacks
- Client-side Enumeration
- JavaScript Analysis
- Browser Developer Tools
- DOM Inspection
- HTTP Request Manipulation
- HTTP Header Injection
- Cross-Site Scripting (XSS)
- DOM XSS
- Stored XSS
- OWASP Top 10
- Web Exploitation Methodology
- Security Testing

---

# Conclusion

The **OWASP Juice Shop** room provides an excellent introduction to modern web application security by combining theory with practical exploitation. Through realistic scenarios, I gained hands-on experience identifying and exploiting authentication weaknesses, discovering hidden administrative functionality, and performing both DOM-based and persistent Cross-Site Scripting attacks.

Completing this room strengthened my understanding of the OWASP Top 10 and reinforced essential penetration testing skills using Burp Suite and browser developer tools. It also highlighted the importance of secure coding practices such as proper input validation, output encoding, strong authentication mechanisms, and enforcing authorization on the server side.

This room serves as a solid foundation for anyone pursuing web application penetration testing, bug bounty hunting, or broader offensive security learning.

---

Linkedin:[https://www.linkedin.com/feed/update/urn:li:activity:7476975960949567488/]

X:[https://x.com/charisma1385/status/2071204559381287098]

---

#TryHackMe #OWASP #JuiceShop #OWASPJuiceShop #WebSecurity #WebApplicationSecurity #CyberSecurity #InfoSec #PenetrationTesting #EthicalHacking #BurpSuite #BurpIntruder #Proxy #Authentication #PasswordAttack #BruteForce #DictionaryAttack #BrokenAuthentication #BrokenAccessControl #JavaScript #DeveloperTools #DOM #DOMXSS #StoredXSS #CrossSiteScripting #XSS #Injection #OWASPTop10 #HTTP #WebPentesting #SecurityResearch #LearningInPublic #RedTeam #BlueTeam #BugBounty #CTF #AppSec #NetworkSecurity #OffensiveSecurity

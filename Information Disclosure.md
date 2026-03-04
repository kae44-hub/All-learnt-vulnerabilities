# 🔐 Vulnerability Report: Confidential Information Exposure

**Reported by:** KAREN EL HELAYEL  
**Date:** 03/04/2026  
**Security Focus:** Access Control & Information Disclosure  
**Severity:** High  

---

## Executive Summary

This vulnerability assessment was performed as part of a secure coding challenge inspired by security practices recommended by the OWASP security community.

The application exposed sensitive system directories through publicly accessible routes. I was able to access private data through a simple public route, this helped me understand the vulnerability.
The primary risk was **information disclosure due to improper access control enforcement**.

---

## 🎯 Vulnerability Type

- Security Category: Information Disclosure  
- Attack Vector: Web Route Exposure  
- Weakness Type: Insecure Directory Browsing  
- Primary Risk: Unauthorized data access  


---

## 🚨 Vulnerable Implementation (Before Fix)

The system allowed directory traversal-style exposure through route configuration.

```js
/* Directory browsing and file download */

app.use('/ftp', serveIndexMiddleware, serveIndex('ftp', { icons: true }))
app.use('/ftp(?!/quarantine)/:file', servePublicFiles())
app.use('/ftp/quarantine/:file', serveQuarantineFiles())

/*The problem is with the above three lines: we must move them to a more suitable space*/
/* Public metadata directory exposure */

app.use('/.well-known', serveIndexMiddleware, serveIndex('.well-known', { icons: true, view: 'details' }))
app.use('/.well-known', express.static('.well-known'))

/* Sensitive encryption key directory */

app.use('/encryptionkeys', serveIndexMiddleware, serveIndex('encryptionkeys', { icons: true, view: 'details' }))
app.use('/encryptionkeys/:file', serveKeyFiles())

/* Logs exposure */

app.use('/support/logs', serveIndexMiddleware, serveIndex('logs', { icons: true, view: 'details' }))
app.use('/support/logs/:file', serveLogFiles())

/* API documentation exposure */

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument))
 Root Cause Analysis:

The vulnerability existed because:

Public routing middleware exposed sensitive filesystem paths.

No authentication or authorization layer was enforced.

Confidential operational files were stored inside accessible web directories.

Attackers could perform directory enumeration or resource discovery.

 Potential Impact:

If exploited, attackers could:
Attackers can have access to cryptographic keys, understand internal system architecture, extract sensitive data,and exposed to more severe attacks.

🛡 Recommended Mitigation
1- Implement Access Control

Require authentication before accessing sensitive endpoints.

Apply role-based authorization policies.

2- Separate Sensitive Storage

Move confidential files outside public web root directories.

3- Disable Directory Listing

Configure production servers to prevent automatic file indexing.

4- Protect Administrative Interfaces

Restrict debugging and documentation endpoints.



We should always protect confidential data by authentication and authorization layers, meaning routing configuration alone does not guarantee security. 

 Ethical Disclosure Statement:

This vulnerability was discovered in a controlled learning environment for educational purposes.

No production systems were tested or compromised.




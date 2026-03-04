# Vulnerability Report: DOM-Based XSS Prevention

**Reported by:** KAREN EL HELAYEL  
**Date:** 03/04/2026  
**Vulnerability:** DOM-Based Cross-Site Scripting (XSS)  
**Severity:** High  

---

## Overview

DOM-Based Cross-Site Scripting (DOM XSS) is a way for the attacker to inject malicious and untrusted HTML or Javascript input through an input field.

This vulnerability was studied using OWASP Juice Shop as a learning exercise. The main lesson was that all external inputs must be treated as untrusted.

---

## Code Before Fixing the Vulnerability

```ts
filterTable () {
    let queryParam: string = this.route.snapshot.queryParams.q
    if (queryParam) {
      queryParam = queryParam.trim()
      this.dataSource.filter = queryParam.toLowerCase()
      this.searchValue = this.sanitizer.bypassSecurityTrustHtml(queryParam)

      this.gridDataSource.subscribe((result: any) => {
        if (result.length === 0) {
          this.emptyState = true
        } else {
          this.emptyState = false
        }
      })
    } else {
      this.dataSource.filter = ''
      this.searchValue = undefined
      this.emptyState = false
    }
}
      this.emptyState = false
---
## Code After Fixing the Vulnerability
---
filterTable () {
    let queryParam: string = this.route.snapshot.queryParams.q

    if (queryParam) {
      queryParam = queryParam.trim()
      this.dataSource.filter = queryParam.toLowerCase()

      // Treat input as untrusted
      this.searchValue = queryParam

      this.gridDataSource.subscribe((result: any) => {
        if (result.length === 0) {
          this.emptyState = true
        } else {
          this.emptyState = false
        }
      })
    } else {
      this.dataSource.filter = ''
      this.searchValue = undefined
      this.emptyState = false
    }
}

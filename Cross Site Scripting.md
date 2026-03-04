Reported by: KAREN EL HELAYEL 
Date: 3/4/2026
Vulnerability: DOM based XSS Prevention
Overview: DOM-Based Cross-Site Scripting (DOM XSS) is a way for an attacker to inject untrusted Javascript or HTML input into input fields .
Severity: High
#Code before fixing the vulnerabilty:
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

#Code after fixing the vulnerabilty:

filterTable () {
    let queryParam: string = this.route.snapshot.queryParams.q
    if (queryParam) {
      queryParam = queryParam.trim()
      this.dataSource.filter = queryParam.toLowerCase()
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
  I removed line 12 of the initial code and replaced it with line 34 because the input was initially trusted which imposed a vulnerability. We must always treat inputs as untrusted.

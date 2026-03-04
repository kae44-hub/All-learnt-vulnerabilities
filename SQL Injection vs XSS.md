#  SQL Injection vs Cross-Site Scripting (XSS)

##  Overview


Both vulnerabilities are listed in the security risks documented by :contentReference[oaicite:0]{index=0}.

Although both are injection attacks, they target **different layers** of the application.

SQL injection is from the server point of view while XSS is from a client point of view.
---

##  What is SQL Injection?

:contentReference[oaicite:1]{index=1} is a server-side vulnerability that occurs when an attacker injects malicious SQL queries into input fields that interact directly with a database.

###  Target
- Database layer

###  Possible Impact
- Unauthorized data access  
- Data modification  
- Database structure exposure  
- Credential theft  

###  Example Attack Idea

If input is not sanitized:

```sql
SELECT * FROM users WHERE username = 'admin' --';

# Task 15 - Darn SQL Injection (DVWA)

## Objective

To perform SQL Injection attacks on DVWA at different security levels (Low, Medium, High) and understand how vulnerabilities differ.

---

## Tools Used

* Kali Linux
* DVWA (Damn Vulnerable Web Application)
* MariaDB
* Apache2
* Burp Suite (optional)

---

## What is SQL Injection?

SQL Injection is a vulnerability that allows attackers to manipulate database queries by injecting malicious SQL code through user input.

---

## 🔓 Level: LOW

### Payload Used

`1' OR '1'='1`

### Result

* Retrieved all user records
* Authentication bypass successful

### Reason

* No input validation or sanitization
* Direct query execution

---

## 🔓 Level: MEDIUM

### Payload Used

`1 OR 1=1`

### Method

* Modified dropdown input using browser inspect / Burp Suite

### Result

* Retrieved multiple user records

### Reason

* Input escaping present but logic flaw exists
* Client-side restriction bypassed

---

## 🔓 Level: HIGH

### Payload Used

`1' OR '1'='1' #`

### Method

* Used POST request manipulation
* Handled session-based input

### Result

* Successfully extracted multiple records

### Reason

* Partial filtering implemented
* Still vulnerable due to improper query handling

---

## Impact

* Unauthorized access to database
* Leakage of usernames and passwords
* Potential full system compromise

---

## Prevention Techniques

* Use prepared statements (PDO)
* Validate and sanitize inputs
* Use parameterized queries
* Apply least privilege principle
* Implement Web Application Firewall (WAF)

---

## Conclusion

SQL Injection remains a critical vulnerability when user inputs are not handled securely. Even with partial protections, improper implementation can lead to exploitation.

---

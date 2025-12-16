### _Major Task, IV.5_
_Implement WAF/ModSecurity (hardened) + HashiCorp Vault for secrets:_
* _Configure strict ModSecurity/WAF_
* _Manage secrets in Vault (API keys, credentials, environment variables), encrypted and isolated_

***

### _Part 1 of 2_
# 1. ModSecurity (WAF)
## 1.1 Description

[ModSecurity](https://github.com/owasp-modsecurity/ModSecurity/) is an open source **Web Application Firewall (WAF)**. 
* It can be installed as a module inside the **Apache**, **Nginx** or **IIS** web servers (Reverse Proxy).
* It is a **firewall engine** which can inspect traffic on the app web server.
* It can **log and block requests**.

## 1.2 Web Application Firewall (WAF)
A Web Application Firewall (WAF) protects web applications by inspecting, filtering, and monitoring HTTP(S) traffic between the client and the server. Its primary purpose is to detect and block common web-layer attacks such as cross-site request forgery (CSRF), cross-site scripting (XSS), SQL injection, file inclusion, and other payload-based or pattern-based exploits.

Operating at OSI Layer 7, a WAF focuses exclusively on HTTP traffic and does not replace network-layer or host-layer security controls. It is one component within a broader, defense-in-depth security strategy.

When deployed in front of a web application, the WAF acts as a protective reverse proxy. Instead of clients connecting directly to the backend, all requests are routed through the WAF. This setup hides the application server, inspects each request based on security rules, and blocks or challenges suspicious traffic before it reaches the backend.
## External Resources

1. [MODSECURITY HANDBOOK](https://www.feistyduck.com/books/modsecurity-handbook/modsecurity-handbook-getting-started-may-2012.pdf) The Complete Guide to the Popular Open Source Web Application Firewall.

1. [Reference Manual (v3.x)](https://github.com/owasp-modsecurity/ModSecurity/wiki/Reference-Manual-%28v3.x%29)

1. [nginx Security: How To Harden Your Server Configuration](https://www.acunetix.com/blog/web-security-zone/hardening-nginx/)
***


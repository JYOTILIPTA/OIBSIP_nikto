#### **Nikto Vulnerability Scan on Apache (Kali Linux)**



This lab demonstrates how to install and use **Nikto**, an open-source web server vulnerability scanner, to identify potential security issues on a local Apache web server running on **Kali Linux 2024.2 (amd64).**





###### **Steps Performed--**



**1. Verified Apache Web Server**

Started Apache:

```bash

systemctl start apache2

systemctl status apache2





**2. Confirmed port 80 was listening:**



```bash

ss -tulpn | grep 80





**3. Executed the vulnerability scan on localhost:**



```bash

nikto -h 127.0.0.1 -o nikto\_scan\_results.txt





**Nikto scanned port 80 and produced detailed findings (saved in nikto\_scan\_results.txt).**





###### 📄 **Key Findings (Summary)**



Nikto reported several issues, grouped into categories:



**a)Missing Security Headers**



-X-Frame-Options not present --> Site vulnerable to clickjacking.



-X-Content-Type-Options missing --> Browser may interpret files incorrectly → possible MIME-type attacks.



**b)Server Information Leakage**



-Apache version disclosed: Apache/2.4.59 --> Reveals OS \& version → useful for targeted attacks.



\-ETag inode leak --> Can expose internal file metadata (CVE-2003-1418).



**c)Dangerous File Disclosure**



-///etc/hosts read access --> Server allows directory traversal due to malformed URL handling.



**d)Exposure of Sensitive Endpoints**



-/server-status publicly accessible --> Reveals internal Apache metrics.



**e)Multiple PHP Backdoors Detected**



Nikto detected several suspicious scripts such as:



* server.php?filesrc=/etc/hosts



* Meuhy.php?filesrc=/etc/hosts



* content-post.php?filesrc=/etc/hosts



* /shell?cat+/etc/hosts



These indicate:



* Compromised WordPress installation



* Malicious file managers capable of reading system files



* Potential for full system compromise



**f)Remote Command Execution Signatures**



-/login.cgi?cli=aa%20aa%27cat%20/etc/hosts --> Related to D-Link router RCE vulnerability.





###### **Importance of These Findings**

* Missing headers--------------Makes site vulnerable to clickjacking \& MIME attacks
* Information disclosure-------Helps attackers craft targeted exploits
* Directory traversal----------Allows reading sensitive OS files
* PHP backdoors----------------Indicates a hacked or infected server
* Exposed /server-status-------Leaks server load, modules, and active connections
* RCE signatures---------------Suggests potential remote command execution





###### **Conclusion**



The Nikto scan successfully identified multiple critical vulnerabilities. In a real-world environment, the server would require immediate remediation:



* Add security headers
* Restrict /server-status access
* Remove backdoor scripts
* Patch Apache \& PHP
* Harden file permissions
* Review logs for compromise

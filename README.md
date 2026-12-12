# CS 305 – Software Security
**Richard Savage**

## Artemis Financial Project Reflection

### 1. Client and Software Requirements
Artemis Financial is a financial consulting company that helps customers develop plans for savings, retirement, investments, and insurance. The company wanted to modernize its software while protecting sensitive customer information. My responsibility was to identify security vulnerabilities, implement secure communication, and provide checksum verification to protect data integrity.

### 2. Identifying Security Vulnerabilities
I did well identifying vulnerable software dependencies through manual code review and OWASP Dependency-Check. Coding securely is important because it helps prevent unauthorized access, data breaches, and the loss of sensitive information. Software security also helps companies maintain customer trust, protect their reputation, and reduce financial losses.

### 3. Challenges and Learning Experiences
One of the most challenging parts of this project was configuring the self-signed certificate and establishing a secure HTTPS connection. I encountered certificate trust issues in Chrome and used Safari and command-line testing to troubleshoot the problem. This experience helped me better understand digital certificates, encryption, and secure communication.

### 4. Increasing Layers of Security
I increased the application's security by implementing SHA-256 checksum functionality, generating an RSA-2048 certificate, configuring HTTPS, and protecting the keystore password through an environment variable. In future projects, I would use OWASP Dependency-Check, manual code reviews, automated testing, and the National Vulnerability Database to assess vulnerabilities and determine appropriate mitigation strategies.

### 5. Functional and Security Testing
After refactoring the application, I compiled and executed the code using Maven. I independently verified the SHA-256 checksum and confirmed successful TLS 1.3 communication. The automated test completed with zero failures and zero errors. I also performed another dependency-check scan and compared the original and refactored dependency configurations. My security enhancements did not introduce additional application dependencies, although existing vulnerabilities remained. A separate baseline scan would provide stronger evidence for identifying newly introduced vulnerabilities.

### 6. Resources, Tools, and Coding Practices
Throughout this course, I gained experience using Eclipse, Maven, Java Keytool, OWASP Dependency-Check, Java MessageDigest, and command-line testing tools. I also learned the importance of protecting credentials, documenting code, reviewing dependencies, and testing applications after implementing security enhancements. These skills will be useful in future software development and cybersecurity projects.

### 7. Professional Portfolio
I would show future employers my completed Artemis Financial Practices for Secure Software Report. This project demonstrates my ability to implement cryptographic hashing, configure secure communications, identify software vulnerabilities, troubleshoot technical issues, and conduct security testing. These skills will support my future career in computer science and cybersecurity.



# CS305 Portfolio Artifact  
# Artemis Financial Practices for Secure Software Report

# Overview
This portfolio artifact is my Project Two submission from CS 305: Software Security. The client for this project was Artemis Financial, a financial services company that wanted to improve the security of its public web application and better protect sensitive customer data. The goal of the project was to refactor the existing application using secure software practices while maintaining functionality.

# Client Summary and Requirements
Artemis Financial needed stronger protection for customer information during data transmission and improved overall software security. The project requirements included implementing secure communications, improving data integrity, identifying vulnerabilities, and following secure coding standards.

### What I Did Well
One of my strongest contributions in this project was implementing multiple layers of security rather than relying on a single solution. I added SHA-256 checksum functionality to verify data integrity, enabled HTTPS using a self signed certificate, and reviewed dependencies using OWASP Dependency Check. This project reinforced the importance of secure coding because vulnerabilities can expose sensitive data, damage trust, and create financial risk for a company.

### Challenges and Helpful Experience
One challenging part of the project was configuring secure certificates and ensuring the application worked correctly over HTTPS. Another challenge was reviewing dependency scan results and understanding how third party libraries can introduce vulnerabilities. These experiences were helpful because they demonstrated how security extends beyond writing code.

### Layers of Security and Future Use
I increased layers of security by combining hashing, transport encryption, secure configuration, and vulnerability scanning. In the future, I would continue using automated security tools such as static analysis, dependency scanning, penetration testing, and code reviews to assess vulnerabilities and choose mitigation strategies.

### Functional and Secure Testing
To verify the software remained functional and secure after refactoring, I tested the application startup, confirmed secure routes were accessible, and validated that checksum output was generated correctly. I also reviewed configuration settings and dependency scan results to ensure no new vulnerabilities were introduced.

### Resources, Tools, and Practices Used
Resources and tools used in this project included Java Keytool, Spring Boot configuration files, OWASP Dependency Check, GitHub, and secure coding principles. These tools are valuable for future coursework and professional software development because they support testing, version control, and security validation.

### Value to Future Employers
This artifact demonstrates my ability to analyze software security risks, refactor code securely, implement encryption related solutions, test functionality after changes, and document technical work professionally. It also shows that I understand the importance of protecting sensitive data and applying industry best practices in software development.

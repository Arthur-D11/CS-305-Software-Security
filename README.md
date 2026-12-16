# CS-305-Software-Security
My CS-305 Software Security portfolio, including my Artemis Financial project and security reflections.

# CS-305 Software Security Portfolio
# Artemis Financial - Practices for Secure Software
This repository contains my completed practices for Secure Software Report from CS-305. Throughout this project, I worked on improving the security of Java Spring Boot application by implementing SHA-256 hashing, configuring HTTPS, generating a self signed certificate, and using OWASP Dependency check to find potential vunerabilites.

# Portfolio Reflection
# 1. Client Software Requirements
For this project, my client was Artemis Financial, a company that provides financial planning services to its customers. Since the company handles sensitive customer and financial information, protecting that data was really important. The goal was to improve the security of its application by adding a checksum verification feature and establishing secure communication using HTTPS.

# 2. Identifying Vulnerabilities and the Importance of Security
One thing I did well was using OWASP Dependency-Check to identify vulnerabilities in the applications dependencies. I reviewed the results and learned how outdated libraries can create security risks even when the application itself appears to work correctly. Secure coding is important because it helps protect sensitive information, reduce the chances of cyberattacks, and maintains customer trust.

# 3. Challenges during the Assessment
One of the more challenging parts of this project was configuring the security features and making sure everything worked correctly together. I had to troubleshoot the HTTPS configuration and understand the vulnerability scan results. Working through these issues helped me become more comfortable identifying problems and finding solutions.

# 4. Increasing layers of Security
I increased security by generating a self signed certificate, enabling HTTPS on port 8443, and implementing SHA-256 hashing to create a checksum. I also used an environment variable to avoid storing the keystore password directly in the applications configuration. In the future, I would continue using vulnerability scanning tools, manual code reviews, and security documentation to determine what vulnerabilities need attention and how to address them.

# 5.Testing the application
After making the changes, I ran the application in Eclipse and confirmed that the server started successfully using HTTPS. I also tested the /hash in chrome and verified that it displays my unique data string and SHA-256 checksum. I then used OWASP Dependency check to scan the project for known vulnerabilities. The scan identified vulnerabilities in older dependencies, so I learned that a successful application startup does not necessarily mean the software is completely secure. Without a comparable scan from before my changes, I could not confirm whether the number of dependency findings had changed.

# 6.Resources, Tools, and Coding Practices
Some of the tools I used throughout this project included Eclipse, Java, Spring Boot, Maven, Java Keytool, and OWASP Dependency-Check. I also learned more about hashing algorithms, certificates, dependency management, and HTTPS. These tools and practices will be useful in future programming assignments and especially if I decide to pursue a career in cybersecurity.

# 7. Skill to Show Future Employers
I would use this project to demonstrate my understanding of software security and my ability to identify potential vulnerabilities. The report shows how I implemented security features, tested the application, and documented the results. It also demonstrates my troubleshooting and problem solving skills, which I believe are really important for both software development and cybersecurity careers.

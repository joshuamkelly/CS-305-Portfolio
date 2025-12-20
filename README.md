# **CS-305 Software Security Portfolio**

## **Artifact Overview**

The portfolio showcases the Practices for Secure Software Report for CS-305 Software Security. The report targets the protection of a Spring Boot web application offered to a hypothetical company, Artemis Financial. The report discusses the implementation of encrypted communications, hash functions, and vulnerability scan components. The aim is to demonstrate good secure software practices verified by industry-accepted software.

## **Client and Software Requirements**

Artemis Financial is a financial institution dealing with private user and financial information. The primary requirement is securing data transmitted between the client and server to prevent them from being accessed or altered. The application needs to implement HTTPS support, modern cryptography, and testing for publicly known issues in third-party libraries.

## **What I Did Well**

### **Importance of Secure Coding**

One of the major strengths of this project was the implementation of secure communication through HTTPS by using a self-signed TLS certificate and SHA-256 for checksum. Secure programming is important because vulnerabilities lead to breaches of data, lack of trust, and financial loss. This project clearly brought home the point that security has to be embedded in the development process.

## **Challenges and Learning Experience**

The most difficult aspect was obtaining certificates correctly and making sure the application was secure without errors. Performing vulnerability scans and analyzing the scans to interpret the findings from OWASP Dependency-Check was difficult and very educational. I realized how trusted libraries could still cause security concerns when their use is not monitored.

## **Applying Layers of Security**

Security was implemented on multiple layers. The data transmitted was secured using HTTPS and TLS. Hashing using SHA-256 was used to ensure data integrity. Analysis of dependencies was conducted to identify known issues in third-party libraries. Several security layers are engaged to reduce risks and improve security.

## **Functional and Secure Verification**

I was able to test the app by using the Spring Boot app without any errors and ensuring the encryption of the HTTPS in the browser is in place. I utilized the OWASP Dependency-Check as the secondary test to look for any vulnerabilities, ensuring that the enhancements to the app’s security did not introduce any.

## **Tools and Procedures for Future Application**

This project has provided the skills, techniques, and tools that shall be used or applied in future projects. I shall be applying the OWASP Dependency-Check, secure hashing, HTTPS, and certificate management techniques in future projects.

## **What This Artifact Reveals About the Employer**

I believe that this artifact reveals that I am capable of thinking about software security, implementing secure coding techniques, and checking these using common tools. It reveals that I understand the importance of protecting sensitive data and implementing concepts of security in development.

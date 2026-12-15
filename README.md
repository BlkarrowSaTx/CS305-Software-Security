# CS305-Software-Security
# Portfolio 

This repository holds my portfolio work from CS 305 Software Security at Southern New Hampshire University. The artifact included here is my Practices for Secure Software Report for Artemis Financial: CS 305 Project Two Practices for Secure Software Report.

# Reflection
## Who was the client, and what did they need?

Artemis Financial provides tailored plans to help their clients save, plan for retirement, invest and obtain appropriate insurance. They therefore handle large amounts of sensitive client information and run a web application accessible to the general public. They wished to update their systems and ensure the confidentiality and integrity of this information. In particular, they wanted a method to verify the integrity of information transmitted via their web application (i.e., calculate a checksum) and to encrypt communications.

## What did I do well, and why does secure coding matter?

I think I made good choices of algorithms to perform the required functions. All are widely accepted as being secure. I suggested using SHA-256 to calculate checksums, 2048-bit RSA keys, and TLS and AES-256 to encrypt communications, all as recommended by NIST. I described why various other algorithms, such as MD5 and SHA-1, should no longer be used. Other good practices in my code include converting all strings to UTF-8 before hashing (so the result is consistent across different platforms and locales), escaping data before outputting it to the web page, and returning a general error message.

It is important to write code as securely as possible, since any vulnerability could allow an attacker to access all sorts of confidential client information. The consequences to Artemis of such a compromise could be considerable, including financial losses, prosecution under various statutes (e.g., GLBA), and loss of business. Remedying the results of a successful attack would cost many times more than incorporating appropriate security measures during development.

## What part of the vulnerability assessment was challenging or helpful?

I found it difficult to determine from the OWASP Dependency-Check output which vulnerabilities applied to code I had written. A total of 254 vulnerabilities were identified in 14 of 49 dependencies, with the vast majority in various Spring Boot JARs, version 2.2.4. So most did not relate to code I had written. It took some time to determine which issues applied. The diagram showing the steps for a Vulnerability Assessment was very useful, and I used it as a guide for what areas to consider.

## How did I increase layers of security, and how would I assess vulnerabilities in the future?

I added several layers of protection. I generated 2048-bit RSA public and private keys and a corresponding self-signed certificate using keytool, and saved these in a PKCS12 keystore. I amended the application to listen on port 8443 over HTTPS so all communications, including checksum transmission, would be encrypted and the server's identity could be verified. I added a new REST endpoint, /hash, to return a SHA-256 hash of input data, to allow Artemis to verify received data. I took care not to return too much information if an error occurred. I continued to escape outputs to the web page and updated the Maven pom to run OWASP Dependency-Check, so any vulnerable dependencies would be identified during the build.

As mentioned above, I would continue to use OWASP Dependency-Check, refer to NVD and the OWASP Top 10 list of vulnerabilities, and focus on those with high CVSS scores and on exposed components. For this application I would upgrade to a more recent release of Spring Boot, remove the keystore password from application.properties and store it more securely, and obtain a certificate signed by a reputable CA.

## How did I make sure the code was functional and secure?

I tested all the relevant functionality as I developed it. For example, I called the new /hash endpoint and compared the returned hash with that produced by a standalone program to calculate a SHA-256 hash on identical input data, and verified that altering one character gave a totally different result. I accessed https: //localhost:8443/hash in my web browser and checked that it was using SSL, and that my certificate was being presented. I ensured that Maven built the application successfully, and that Tomcat started correctly listening on port 8443, without any errors. Finally I went over all the source code looking for any errors, either functional or security-related.

Having made relatively few and limited changes to the original application, and not introducing any further third-party dependencies (I used the MessageDigest class to calculate hashes), I felt justified in running OWASP Dependency-Check again to identify any problems I may have inadvertently introduced. I also repeated all previous tests and code inspection.

## What resources, tools, or coding practices will help me in the future?

I found the following useful and would use again:
- OWASP Dependency-Check plugin for Maven 
- Keytool to create keystores and certificates 
- MessageDigest and SecureRandom classes, rather than trying to write my own equivalent functionality
- Various properties in application.properties to control SSL 
- Relevant NIST publications, FIPS 180-4, 197 and 203, and RFC 8446, describing currently recommended algorithms 

I would continue to practice escape outputs, fail without leaking details, avoid hard-coding sensitive information, make minimal scope changes, and re-test thoroughly after amending code.

## What would I show future employers? 

The Practices for Secure Software report contained in this repository demonstrates an ability to select appropriate encryption techniques and describe why they are suitable, create a certificate and amend an application to use it to provide SSL, amend an application to calculate a SHA-256 checksum, use OWASP Dependency-Check, inspect code for security defects, and prepare a suitable report for the client.

This would be a good example to discuss in an interview of taking an application through all stages of secure development: reviewing what was in place, making and implementing recommendations, testing, and writing up my findings. I would therefore be demonstrating that I see security as something to consider throughout my role. 



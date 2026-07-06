# NSAA-Lab

Laboratory reports for the **Network Security Authentication & Authorization (NSAA)** course of the Master in Cybersecurity (UPC). This repository details the practical implementation of password cracking techniques and the development of secure authentication mechanisms for web servers.

---

## Part 1: Password Cracking and Cryptanalysis

### Lab 1: Cracking Passwords with John the Ripper
This assignment focuses on utilizing John the Ripper (JtR) to crack Raw-MD5 password hashes. The laboratory compares different cracking strategies, specifically evaluating the efficiency of Hybrid Mask Mode versus Single Crack Mode. Key activities include:
* Configuring custom rules in the `john-local.conf` file to avoid permanently altering the program's original source code.
* Utilizing Hybrid Mask Mode to efficiently offload raw character and digit generation to the mask engine, while reserving rules exclusively for linguistic modifications like case toggling and substitutions.
* Demonstrating the theoretical limitations of Single Crack Mode, proving empirically that attempting to load millions of static rules into RAM to generate random character spaces causes the system to collapse and abort the search.

---

## Part 2: Secure Server Authentication & Authorization

### Lab 2: Session Management and Key Derivation
This exercise enhances the baseline security of a Node.js Express server. The work involves implementing secure session termination and protecting stored credentials. Key implementations include:
* Creating a `/logout` endpoint that securely terminates user sessions by executing the `res.clearCookie()` method to delete HTTP-only JSON Web Token (JWT) cookies.
* Replacing the storage of plain-text passwords with a strong key derivation function by integrating the `scrypt-mcf` package.
* Generating Modular Crypt Format (MCF) hashes using scrypt and asynchronously verifying user credentials against a local JSON database during the login process.

### Lab 3: Identity Providers and Passport.js Integration
This report covers the refactoring of custom authorization middleware by transitioning to the industry-standard Passport.js framework. The assignment explores standard JWT strategies and third-party OpenID Connect (OIDC) integrations. Key activities include:
* Securing intranet routes using the `passport-jwt` strategy, which includes the creation of a custom cookie extractor function to retrieve tokens.
* Implementing an OIDC authentication flow using the `openid-client` library alongside Express session management.
* Registering an OAuth 2.0 Web Application in the Google Cloud Console to allow users to authenticate seamlessly via Google identity services.
* Intercepting Google's callback to validate authorization codes and subsequently issuing local JWTs for unified intranet access.

### Lab 4: RADIUS Server Authentication
This laboratory focuses on securely bridging a web application with a network-level authentication infrastructure. The assignment involves:
* Creating a custom `local-radius` Passport strategy using the `node-radius-client` package to intercept web login forms.
* Routing login credentials to a dedicated FreeRADIUS server, which was previously configured with a Certification Authority (CA) and EAP types.
* Resolving VirtualBox NAT routing blockages by configuring a Bridged Adapter, ensuring seamless communication between the Node.js application and the RADIUS virtual machine.
* Validating the authentication flow by translating RADIUS Access-Accept packets into secure local JWT generation.

---

## Author
Andrea Piñón Rattia
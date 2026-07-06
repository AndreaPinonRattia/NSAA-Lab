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

### Lab 2: Session Management and Local JWT Strategy
This exercise enhances the baseline security of a Node.js Express server by addressing session management and key derivation. Key implementations include:
* Creating a `/logout` endpoint that securely terminates user sessions by executing the `res.clearCookie()` method to delete HTTP-only JSON Web Token (JWT) cookies.
* Replacing the storage of plain-text passwords with a strong key derivation function by integrating the `scrypt-mcf` package to generate and verify Modular Crypt Format (MCF) hashes.
* Securing intranet routes by transitioning to the Passport.js framework and implementing the `passport-jwt` strategy.
* Creating a custom cookie extractor function to securely retrieve tokens during the authorization flow.

### Lab 3: Identity Providers and RADIUS Integration
This laboratory expands the server's authentication capabilities by integrating external identity providers and a network-level authentication infrastructure. The assignment involves:
* Implementing an OpenID Connect (OIDC) authentication flow using the `openid-client` library alongside Express session management.
* Registering an OAuth 2.0 Web Application in the Google Cloud Console to allow users to authenticate seamlessly via Google identity services.
* Intercepting Google's callback to validate authorization codes and subsequently issuing local JWTs for unified intranet access.
* Creating a custom `local-radius` Passport strategy using the `node-radius-client` package to securely route login credentials to a dedicated FreeRADIUS server.
* Resolving VirtualBox NAT routing blockages by configuring a Bridged Adapter, ensuring seamless communication between the Node.js application and the RADIUS virtual machine.

---

## Author
Andrea Piñón Rattia

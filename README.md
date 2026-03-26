# ADCS-ESC-Attacks

This repository contains materials and demonstrations related to my deep-dive practical walkthrough of **Active Directory Certificate Services (AD CS)** escalation attacks, detailing techniques from ESC1 through ESC9.

📖 **Read the full blog post:** [ADCS ESC Attacks on Medium](https://medium.com/@iam_elango/adcs-esc-attacks-f940aad15b45)

---

## 🔍 Overview of Attacks Covered

AD CS misconfigurations offer powerful attack paths allowing a low-privileged domain user to elevate privileges, often resulting in a Domain Admin TGT. The blog and this repository detail the following techniques:

- **ESC1 (Subject Name Injection):** Exploiting misconfigured templates that allow requesters to supply the Subject Alternative Name (SAN) (`EnrolleeSuppliesSubject`), allowing full impersonation of arbitrary users.
- **ESC2 (Any Purpose EKU):** Abusing templates with the 'Any Purpose' EKU (or no EKU). The issued certificate acts as a universal key, allowing attackers to request certificates for other users via the `Certificate Request Agent` role.
- **ESC3 (Certificate Request Agent Chaining):** Leveraging two complimentary templates—one to obtain a `Certificate Request Agent` certificate, and another to request an authentication certificate on behalf of a highly privileged user.
- **ESC4 (Insecure Template Permissions):** Taking advantage of weak ACLs (e.g., `GenericAll` or `WriteOwner`) over a template to reconfigure it into a vulnerable state, subsequently executing an ESC1-style attack.
- **ESC6 (Vulnerable CA Configuration):** Exploiting the CA-level setting `EDITF_ATTRIBUTESUBJECTALTNAME2`, which allows any request to contain an arbitrary SAN, rendering even secure templates susceptible to impersonation.
- **ESC7 (Excessive CA Privileges):** Utilizing `Manage CA` and `Manage Certificates` rights directly on the Certificate Authority server to forcefully issue requests from administrative templates such as `SubCA`.
- **ESC8 (NTLM Relay to Web Enrollment):** Coercing a machine (like a Domain Controller) to authenticate to an attacker, then relaying that NTLM authentication to a poorly secured AD CS HTTP Web Enrollment interface to steal a certificate.
- **ESC9 (Weak Certificate Binding):** Abusing templates missing the `objectSid` extension (`CT_FLAG_NO_SECURITY_EXTENSION`) combined with weak `StrongCertificateBindingEnforcement`. Attackers manipulate a compromised user's UPN to trick Active Directory into mapping a new certificate to anomalous identities (e.g., Domain Admin).

## 🛠️ Tools Used
- **Enumeration & Requests:** [Certipy](https://github.com/ly4k/Certipy), Certify
- **Conversion:** OpenSSL (.pem to .pfx)
- **TGT Requests (PKINIT):** Rubeus
- **Relaying & Coercion:** Impacket (ntlmrelayx), NetExec (coerce_plus, PetitPotam layout)
- **Active Directory Modification:** PowerView (Set-DomainObject)

---
*If you are exploring these attacks in your own home lab or studying for an engagement, refer to the [blog](https://medium.com/@iam_elango/adcs-esc-attacks-f940aad15b45) for detailed command breakdowns, screenshots, and configuration steps for each vulnerability.*

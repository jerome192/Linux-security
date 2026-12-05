# Final Security Assessment Report

## 1. Executive Summary

This report presents the results of a practical, evidence-based security assessment conducted against an Ubuntu-oriented Linux server within a controlled VirtualBox laboratory environment.

The assessment followed a structured security assessment lifecycle:

**Build → Baseline → Assess → Find → Remediate → Validate → Document**

The investigation began with network reconnaissance from Kali Linux to identify active hosts and determine the intended assessment target independently of previously collected system configuration information.

The reconnaissance identified three active hosts within the authorized laboratory network. Following host profiling and TCP service enumeration, `192.168.100.101` was selected as the provisional assessment target based on its Ubuntu-specific OpenSSH service identification.

The selected target exposed one open TCP service:

- SSH — TCP port 22
- OpenSSH `9.6p1`
- Ubuntu package revision `3ubuntu13.19`

The SSH service was subsequently examined from a remote, unauthenticated assessment perspective. Testing covered service identification, authentication method enumeration, username enumeration reliability, advertised cryptographic algorithms, and the algorithms selected during an observed SSH negotiation.

The findings analysis did not establish a confirmed SSH vulnerability. Two configuration-related observations were retained for consideration:

- Password authentication was advertised by the SSH service.
- SHA-1-based HMAC algorithms were included among the server's advertised cryptographic options.

Neither observation independently demonstrated an exploitable weakness.

The remediation and hardening phase therefore resulted in a decision not to modify the target's SSH configuration. Since no changes were implemented, post-remediation effectiveness testing was not applicable during the security validation phase. Existing assessment evidence was reviewed and its limitations documented.

**Overall assessment outcome:** The documented reconnaissance and SSH security assessment activities were completed. No confirmed vulnerability was established within the assessed scope. This conclusion does not establish that the entire target system is free from vulnerabilities.

---

## 2. Environment and Assessment Scope

### 2.1 Laboratory Environment

The assessment was conducted within a controlled VirtualBox environment.

| Component | Description |
|---|---|
| Virtualization platform | Oracle VirtualBox |
| Assessment platform | Kali Linux |
| Target environment | Ubuntu Server |
| Assessment network | `192.168.100.0/24` |
| Kali assessment IP | `192.168.100.100` |
| Assessment interface | `eth1` |
| Selected target IP | `192.168.100.101` |

The laboratory also contained a Windows infrastructure host identified during reconnaissance.

### 2.2 Assessment Scope

The authorized reconnaissance scope covered:

`192.168.100.0/24`

The primary assessment target was:

`192.168.100.101`

The technical assessment focused on the SSH service identified on TCP port 22.

The Windows infrastructure host at `192.168.100.10` was identified and profiled during reconnaissance but was not selected as the primary assessment target.

### 2.3 Assessment Perspective

The security assessment was conducted remotely from Kali Linux.

The approach followed a black-box assessment perspective: target identification and service investigation were based on externally observable network responses rather than relying on previously collected internal configuration information.

The SSH assessment remained unauthenticated. Successful user authentication and authenticated access to the target were not established.

---

## 3. Assessment Methodology

The project followed a structured assessment process.

### 3.1 Environment Construction

A controlled virtual laboratory was established to provide an environment for Linux security assessment activities.

The environment included Kali Linux as the assessment platform and an Ubuntu Server system as the intended Linux target.

### 3.2 Baseline Evidence

The target environment was documented before the black-box assessment.

Baseline documentation established the intended system configuration and provided a reference for understanding the laboratory environment.

The baseline information was not used to assume the target's identity during reconnaissance.

### 3.3 Network Reconnaissance

ARP-based host discovery was conducted to identify active systems within the authorized network.

Nmap was subsequently used to investigate exposed TCP ports, service information, and available operating-system indicators.

The reconnaissance process supported evidence-based target selection.

### 3.4 SSH Security Assessment

The SSH service identified during reconnaissance was examined using:

- Netcat for service banner identification.
- Metasploit SSH version scanning for additional service fingerprinting.
- Nmap SSH authentication-method enumeration.
- Metasploit SSH username enumeration.
- Verbose SSH negotiation output for examining advertised and negotiated cryptographic algorithms.

### 3.5 Findings Analysis

Collected observations were evaluated to distinguish confirmed security findings from informational observations, potential hardening considerations, and inconclusive testing results.

### 3.6 Remediation and Hardening Evaluation

Potential security improvements were considered against the available assessment evidence.

Configuration changes were not introduced solely to demonstrate remediation activity.

### 3.7 Security Validation

Existing assessment evidence was reviewed to evaluate the consistency of the documented findings and conclusions.

Because no remediation changes were implemented, post-remediation effectiveness testing was not applicable.

---

## 4. Reconnaissance Results

### 4.1 Host Discovery

ARP-based host discovery identified three active hosts within the authorized network:

| IP Address | Observation |
|---|---|
| `192.168.100.100` | Kali assessment machine |
| `192.168.100.10` | Additional active host |
| `192.168.100.101` | Additional active host |

The Kali assessment machine was excluded from the candidate target list.

### 4.2 Host Profiling

Both additional hosts were examined through comprehensive TCP port scanning and service enumeration.

**Host: `192.168.100.10`**

The scans identified:

- 24 open TCP ports.
- 65,511 filtered TCP ports.
- DNS, Kerberos, MSRPC, NetBIOS, LDAP, SMB, and other Microsoft infrastructure-related services.
- Hostname: `DANQUIXSECURE`.
- Domain: `dsecure.local`.
- Microsoft Active Directory identification.

The combination of services and domain information provided strong evidence that this host performed a Windows domain infrastructure role.

Nmap suggested Windows Server 2022 as an operating-system match, but the identification was not conclusive.

**Host: `192.168.100.101`**

The scans identified one open TCP port:

| Port | Service | Version |
|---|---|---|
| `22/tcp` | SSH | OpenSSH `9.6p1 Ubuntu 3ubuntu13.19` |

The remaining TCP ports were reported as closed.

The Ubuntu-specific SSH banner provided a strong indication that the host was running an Ubuntu-based system. However, the service banner and ambiguous operating-system fingerprinting did not independently establish the exact operating system.

### 4.3 Target Selection

Based on the collected reconnaissance evidence, `192.168.100.101` was selected as the provisional assessment target.

The selection was consistent with the project's objective of assessing an Ubuntu Linux server.

The target was selected using independently collected network and service information rather than assuming its identity from the baseline documentation.

### 4.4 Reconnaissance Outcome

The reconnaissance phase established:

- Three active hosts within the authorized network.
- Two additional candidate systems requiring profiling.
- A Windows domain infrastructure role for `192.168.100.10`.
- An Ubuntu-specific OpenSSH service on `192.168.100.101`.
- TCP port 22 as the only open TCP port identified on the selected target.

The reconnaissance activities did not establish a security vulnerability.

---
## 5. SSH Security Assessment

### 5.1 Service Identification

The SSH service returned the following banner:

`SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19`

Metasploit service fingerprinting independently identified the same OpenSSH implementation and version.

### 5.2 Authentication Methods

Nmap SSH authentication-method enumeration identified two advertised methods:

- `publickey`
- `password`

The availability of password authentication represents an additional authentication path that may require consideration under an organization's security policy.

However, the assessment did not establish weak credentials, inadequate authentication controls, successful unauthorized authentication, or an authentication bypass.

The advertised methods also did not establish whether public-key authentication was enforced exclusively.

**Assessment outcome:** Potential hardening observation. Insufficient evidence to classify as a vulnerability.

The agreement between the two assessment methods corroborated the service identification.

However, version disclosure alone did not establish that the service was vulnerable. Distribution-specific security patches and package revisions must be considered when evaluating software version information.

**Assessment outcome:** Informational observation. No vulnerability established.

### 5.3 Username Enumeration

The Metasploit SSH username enumeration module was used to investigate whether the service disclosed valid usernames through its responses.

The module performed false-positive validation and reported unreliable results before aborting the enumeration attempt.

Consequently:

- No usernames were verified.
- No reliable username enumeration result was obtained.
- No username-disclosure vulnerability was established.

The result remains inconclusive. It does not demonstrate that every possible username enumeration technique would be unsuccessful.

**Assessment outcome:** Inconclusive test.

### 5.4 Cryptographic Algorithm Proposals

The SSH server advertised several categories of cryptographic algorithms:

- Key exchange algorithms.
- Host-key algorithms.
- Encryption algorithms.
- Message authentication algorithms.
- Compression algorithms.

The advertised options included modern algorithms as well as SHA-1-based HMAC options.

The presence of SHA-1-based MAC algorithms was retained as a cryptographic configuration consideration.

However, an advertised algorithm is not necessarily selected during a connection. Its presence alone does not demonstrate that the observed session used it or that the service was exploitable.

It is also important to distinguish HMAC-SHA1 from SHA-1 digital signatures. They are different cryptographic constructions.

**Assessment outcome:** Potential cryptographic hardening observation. No demonstrated vulnerability.

### 5.5 Negotiated Cryptographic Algorithms

The verbose SSH connection output identified the algorithms selected during the observed connection.

| Component | Negotiated algorithm |
|---|---|
| Key exchange | `sntrup761x25519-sha512@openssh.com` |
| Host key | `ssh-ed25519` |
| Server-to-client cipher | `chacha20-poly1305@openssh.com` |
| Client-to-server cipher | `chacha20-poly1305@openssh.com` |
| MAC | Implicit |
| Compression | `none` |

The observed connection used a hybrid key exchange combining SNTRUP761 with X25519, an Ed25519 host key, and ChaCha20-Poly1305 in both communication directions.

Because ChaCha20-Poly1305 is an authenticated encryption construction, a separate MAC was not negotiated.

These results demonstrate that the observed connection used modern cryptographic mechanisms.

They do not establish that every algorithm advertised by the server is equally appropriate or that all client connections would negotiate the same algorithms.

**Assessment outcome:** No cryptographic weakness demonstrated in the observed negotiation.

### 5.6 ECDSA P-256 Scanner Annotation

The Metasploit scanner labelled `ecdsa-sha2-nistp256` as a weak elliptic curve.

This was retained as a scanner-generated annotation for evaluation.

However, the annotation alone did not establish a vulnerability. No independent evidence demonstrated that the advertised algorithm was exploitable or compromised the observed connection.

**Assessment outcome:** Unverified scanner annotation. Not classified as a finding.

### 5.7 SSH Host-Key Consistency

During the verbose SSH connection, the server presented an Ed25519 host-key fingerprint:

`SHA256:KtTKNwLqePyraXQoPuJ7zSRWNAF0ZhnIZKCY2eZ9stY`

The Kali client reported that the presented key matched the previously recorded key in its `known_hosts` file.

This demonstrated consistency with the previously recorded host key. It did not independently establish the identity of the remote system.

The successful exchange of SSH `NEWKEYS` messages demonstrated that transport negotiation progressed to the point where the negotiated keys were activated.

It did not establish successful user authentication.

**Assessment outcome:** Informational observation.

---

## 6. Findings and Risk Analysis

The findings analysis evaluated the collected observations according to their evidential strength.

### 6.1 Consolidated Assessment Results

| Observation | Assessment result | Classification |
|---|---|---|
| OpenSSH version identified | Version identified; vulnerability not established | Informational |
| Password authentication advertised | Additional authentication exposure to consider | Potential hardening observation |
| Public-key authentication advertised | Authentication method identified | Informational |
| Username enumeration attempt | Tool aborted due to unreliable results | Inconclusive |
| SHA-1-based MAC algorithms advertised | Cryptographic configuration consideration | Potential hardening observation |
| Modern algorithms negotiated | No weakness demonstrated in the observed session | Informational |
| ECDSA P-256 scanner warning | Not independently substantiated | Unverified observation |
| SSH host-key consistency | Previously recorded key matched | Informational |

### 6.2 Confirmed Vulnerabilities

No confirmed SSH vulnerability was established through the evidence collected during the assessment.

In particular:

- The OpenSSH version banner did not independently establish a vulnerability.
- Advertised password authentication did not demonstrate weak credentials or unauthorized access.
- The username enumeration attempt did not produce verified usernames.
- Advertised SHA-1-based MAC algorithms were not selected during the observed connection.
- The ECDSA P-256 scanner annotation was not independently substantiated.
- The observed SSH negotiation did not demonstrate a cryptographic weakness.

### 6.3 Risk Interpretation

The password authentication and SHA-1-based MAC observations remain relevant for security policy and configuration review.

Their acceptability depends on the system owner's security requirements, operational environment, and compatibility considerations.

The available evidence was insufficient to classify either observation as a confirmed vulnerability.

No unsupported severity rating was assigned.

---


## 7. Remediation and Hardening Decisions

### 7.1 Remediation Evaluation

The remediation phase evaluated whether the identified observations justified changes to the target's SSH configuration.

Two observations were considered:

1. Password authentication was advertised.
2. SHA-1-based MAC algorithms were advertised.

Potential hardening measures were considered, including disabling password authentication where key-based authentication is required by policy and removing legacy MAC algorithms where organizational cryptographic requirements justify doing so.

However, the assessment did not establish a vulnerability or demonstrate that these changes were necessary within the current scope.

### 7.2 Remediation Decisions

| Observation | Potential hardening consideration | Decision |
|---|---|---|
| Password authentication advertised | Consider key-only authentication where required by policy | No configuration change |
| SHA-1-based MAC algorithms advertised | Consider restricting legacy algorithms according to cryptographic policy | No configuration change |

### 7.3 Changes Implemented

No remediation or hardening changes were implemented.

Specifically:

- Password authentication was not disabled.
- SSH authentication settings were not modified.
- Advertised SSH cryptographic algorithms were not modified.
- The target's existing SSH configuration was left unchanged.

The decision preserved the existing configuration because the available assessment evidence did not justify corrective changes.

### 7.4 Residual Security Considerations

The following considerations remain:

- Password authentication continues to be available.
- SHA-1-based MAC algorithms remain among the advertised options.
- The organization's intended SSH security policy was not established.
- Password strength and account-level authentication controls were not independently verified.

These considerations remain subject to the system owner's security requirements and operational environment.

**Remediation outcome:** Evaluation completed. No configuration changes implemented.

---

## 8. Security Validation

### 8.1 Validation Scope

The validation phase focused on reviewing existing reconnaissance and SSH assessment evidence.

The review covered:

- SSH service identification and version information.
- Advertised authentication methods.
- Username enumeration results.
- Advertised cryptographic algorithms.
- Negotiated SSH algorithms.
- Previously recorded SSH host-key consistency.
- Consistency between the assessment evidence and findings analysis.

### 8.2 Validation Results

The existing evidence was reviewed to determine whether the findings and conclusions remained consistent with the recorded observations.

The review did not introduce additional technical testing or new vulnerabilities into the assessment scope.

### 8.3 Post-Remediation Testing

No remediation or hardening changes were implemented during Phase 5.

Consequently, post-remediation effectiveness testing was not applicable.

In particular:

- No post-remediation configuration comparison was performed.
- No independent verification of the current SSH server configuration was conducted during this phase.
- No additional authentication testing was performed.
- No new service enumeration was conducted.
- No remediation effectiveness tests were performed.

The absence of post-remediation testing must not be interpreted as successful remediation or proof that the identified configuration observations carry no security implications.

**Validation outcome:** Existing assessment evidence reviewed. Post-remediation testing not applicable.

---

## 9. Assessment Limitations

The conclusions in this report must be interpreted within the scope and limitations of the documented activities.

### 9.1 Network Assessment Limitations

- Reconnaissance focused on host discovery and TCP service identification.
- The documented port scans covered TCP ports; no UDP assessment is claimed.
- Operating-system fingerprinting did not conclusively establish the exact operating-system version of the selected target.
- Service banners provide useful identification information but may be modified or misleading.

### 9.2 SSH Assessment Limitations

- The SSH assessment was conducted remotely and without successful user authentication.
- No valid credentials were established.
- No successful SSH login was demonstrated.
- Username enumeration remained inconclusive.
- No authenticated post-login security assessment was conducted.
- No brute-force testing was performed.
- Advertised cryptographic algorithms were examined, but exhaustive exploitability testing was not performed.
- The negotiated algorithm results represent one observed SSH connection.

### 9.3 Remediation and Validation Limitations

- No SSH configuration changes were implemented.
- No post-remediation configuration comparison was performed.
- No independent verification of the target's current SSH configuration was conducted during validation.
- No remediation effectiveness testing was performed.

### 9.4 Overall Scope Limitation

The assessment focused on the only open TCP service identified on the selected target during the documented reconnaissance.

The findings do not establish that the entire target system is free from vulnerabilities.

Other areas of system security, including services outside the documented scope, authenticated functionality, and attack surfaces not examined during this project, remain outside the conclusions of this report.

---

## 10. Conclusion

This project applied a structured, evidence-based security assessment process within a controlled Linux laboratory environment.

The assessment began with network reconnaissance and independent target identification. The selected target, `192.168.100.101`, exposed OpenSSH on TCP port 22 as its only identified open TCP service during the documented reconnaissance.

The SSH service was examined through remote service identification, authentication-method enumeration, username enumeration reliability testing, cryptographic algorithm analysis, and verbose SSH negotiation.

The collected evidence identified several configuration-related observations, but none was sufficient to establish a confirmed SSH vulnerability.

The remediation and hardening phase evaluated the observations and determined that no configuration changes were justified by the available evidence. Consequently, no remediation was implemented.

The subsequent validation phase reviewed the existing assessment evidence and documented why post-remediation testing was not applicable.

The project therefore completed its documented assessment lifecycle:

**Build → Baseline → Assess → Find → Remediate → Validate → Document**

The final outcome is a documented assessment supported by reconnaissance results, technical observations, evidence-based findings analysis, remediation decisions, validation review, and clearly stated limitations.

The absence of confirmed vulnerabilities within the assessed scope should not be interpreted as proof of complete system security.

---

## 11. Evidence and Documentation References

The following documents contain the detailed methodology, technical observations, evidence, and decisions supporting this report.

### 11.1 Laboratory and Baseline Documentation

- [Environment Design](../lab-environment/environment-design.md)
- [Users and Groups](../lab-environment/users-and-groups.md)
- [Access Control](../lab-environment/access-control.md)
- [Baseline Assessment](../baseline/baseline-assessment.md)

### 11.2 Security Assessment Documentation

- [Reconnaissance](../assessments/reconnaissance.md)
- [SSH Assessment](../assessments/ssh-assessment.md)
- [Findings Analysis](../assessments/findings-analysis.md)
- [Remediation and Hardening](../assessments/remediation-and-hardening.md)
- [Security Validation](../assessments/security-validation.md)

### 11.3 Assessment Evidence

The supporting screenshots and raw SSH negotiation output are maintained in:

`assessments/evidence/`

Relevant evidence includes:

**Reconnaissance**
- `host-discovery.png`
- `host-101-scan-01.png`
- `host-101-scan-02.png`

**SSH Assessment**
- `ssh-service-discovery.png`
- `ssh-metasploit-version.png`
- `auth-methods.png`
- `ssh-username-enumeration.png`
- `ssh-algorithm-proposals.png`
- `ssh-negotiated-algorithms.png`
- `ssh-verbose-negotiations.png`
- `ssh-verbose-negotiation.txt`

The evidence files provide supporting records for the observations and conclusions documented throughout the assessment.

---

**End of Report**

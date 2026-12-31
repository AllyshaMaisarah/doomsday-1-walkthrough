# VulnHub Doomsday: 1 – CTF Walkthrough

* **Name:** Allysha Maisarah Binti Zakaria
* **ID:** 52215226181
* **Group / Class:** L01-B01

Technical walkthrough and challenge completion for **Doomsday: 1**, a two-virtual-machine Capture the Flag (CTF) exercise.

| | |
|---|---|
| **Platform** | VulnHub |
| **Challenge author** | c0rruptedb1t |
| **Release date** | 31 December 2019 |
| **Format** | Two virtual machines, isolated lab |
| **Result** | Completed on the second attempt, after nine experimental iterations |

> [!WARNING]
> This walkthrough contains spoilers. All work was carried out in an isolated laboratory against intentionally vulnerable machines. Exploit input, credentials and controller code are omitted.

## Contents

1. [Challenge overview](#1-challenge-overview)
2. [Laboratory setup and reconnaissance](#2-laboratory-setup-and-reconnaissance)
3. [Portal and mailbox investigation](#3-portal-and-mailbox-investigation)
4. [Engineering artifacts and access](#4-engineering-artifacts-and-access)
5. [Internal environment and validation](#5-internal-environment-and-validation)
6. [Challenge completion](#6-challenge-completion)
7. [Conclusion and learning outcomes](#7-conclusion-and-learning-outcomes)

## Weaknesses identified

| Area | Weakness | Section |
|---|---|---|
| Employee portal login | SQL injection | [2.3](#23-employee-portal-assessment) |
| Email lookup | Unintended access to application-readable files | [3.1](#31-email-lookup-functionality) |
| Stheno Dev Tool | Delimiter injection and insufficient authorization in account record handling | [4.2](#42-stheno-dev-tool-assessment) |
| Developer environment | Command injection | [4.3](#43-developer-and-privileged-access-milestones) |
| Privileged executable | Insecure search-path handling | [4.3](#43-developer-and-privileged-access-milestones) |

---

## 1. Challenge overview

### 1.1 Challenge objective

Doomsday: 1 is a two-virtual-machine CTF exercise conducted in an isolated laboratory environment. Unlike a conventional boot-to-root challenge, completion depends on the simulated application outcome. The countdown and result page provide indicators of challenge completion.

![VulnHub listing for Doomsday: 1, showing the release date and author](images/figure-01.png)

*Figure 01. VulnHub challenge listing (cropped).*

### 1.2 Initial unsuccessful attempt

The initial attempt concluded before the required objective was achieved, and the application reported an unsuccessful result. This outcome established the need to reassess the approach and examine the challenge requirements more closely before undertaking a second attempt.

![Challenge homepage with a "Time until doomsday device is activated" countdown panel](images/figure-02.png)

*Figure 02. Challenge homepage and countdown interface (not the initial failure screen).*

## 2. Laboratory setup and reconnaissance

### 2.1 VirtualBox laboratory configuration

The imported virtual appliances referenced the Linux host-only adapter `vboxnet0`. The adapter configuration was adjusted for the Windows host, and the network identities of both virtual machines were verified independently of their appliance names. Both systems remained within the isolated laboratory.

### 2.2 Service identification

Initial reconnaissance identified SSH, a filtered DNS service, HTTP, POP3 and an unfamiliar custom application. The web application was selected for further examination to establish context concerning users and the development environment.

| Port | State | Service |
|---|---|---|
| 22/tcp | open | ssh |
| 53/tcp | filtered | domain |
| 80/tcp | open | http |
| 110/tcp | open | pop3 |
| 30109/tcp | open | unknown |

![Port scan result listing the five services in the table above](images/figure-03.png)

*Figure 03. Original service inventory, cropped to the result table.*

### 2.3 Employee portal assessment

Assessment of the corporate portal identified an SQL injection weakness within its authentication boundary. Protected functionality subsequently became accessible, as documented in the challenge write-up. This result provided the basis for further examination of the portal.

![Employee portal login form showing the error "Username/Password Does not exist"](images/figure-04.png)

*Figure 04. Original employee portal login screen showing a failed login.*

## 3. Portal and mailbox investigation

### 3.1 Email lookup functionality

The email lookup feature was designed to return employee information. Assessment identified unintended access to application-readable files, including information concerning the result page and developer account records. Figure 05 illustrates the intended lookup functionality.

![Email lookup request for the user robert, returning robert@stheno.org](images/figure-05.png)

*Figure 05. Normal employee email lookup (cropped; exploit input omitted).*

### 3.2 Employee mailbox investigation

Examination of the POP3 service revealed four relevant artifacts:

- `Project Phoenix.pdf`
- `Project Atlas.pdf`
- `family.jpg`
- `SthenoDev.zip`

These provided engineering context and material for investigating the development application. The apparent photograph warranted additional examination because it was not a conventional image file.

![Email from ella to robert explaining that a copy of the Main Controller source is attached](images/figure-06.png)

*Figure 06. Mailbox excerpt describing the preserved Main Controller attachment; credentials omitted.*

### 3.3 Original source recovery

File-type examination identified `family.jpg` as encrypted data. Using material provided within the challenge, the original controller source file, `MC.cpp`, was recovered. This file was retained as the reference artifact for subsequent experimental comparisons.

![Terminal output identifying family.jpg as PGP-encrypted data and decrypting it to the 283-line MC.cpp](images/figure-07.png)

*Figure 07. Recovered-source identification and artifact metadata (cropped; controller code omitted).*

## 4. Engineering artifacts and access

### 4.1 Project Phoenix and Project Atlas

Project Phoenix described the simulated environment and its engineering design, while Project Atlas described the development environment and responsibilities. These documents later supported the distinction between software validation and observed system behaviour. The recovered source remained the baseline.

### 4.2 Stheno Dev Tool assessment

The recovered client provided context for the previously unidentified TCP service. Its protocol incorporated version verification and an obfuscated challenge-response stage. Examination identified delimiter injection and insufficient authorization in account record handling. The reported outcome was access to developer functionality.

![Stheno Software Dev Login menu with the options Login, Create Account and Disconnect](images/figure-08.png)

*Figure 08. Stheno Dev Tool authentication menu (cropped).*

### 4.3 Developer and privileged access milestones

The developer environment exhibited command injection, while a privileged executable exhibited insecure search-path handling. The resulting developer and root identities are documented in Figures 09 and 10. Privileged access represented an intermediate milestone rather than completion of the challenge.

![Identity output: uid=1001(developer) gid=1001(developer) groups=1001(developer)](images/figure-09.png)

*Figure 09. Developer identity output, UID 1001 (cropped).*

![Identity output: uid=0(root) gid=1001(developer) groups=1001(developer)](images/figure-10.png)

*Figure 10. Root identity output, UID 0 (cropped).*

## 5. Internal environment and validation

### 5.1 Internal environment investigation

The second virtual machine provided software distribution, an HTTP status page and a custom management service. Project Phoenix described a multi-stage software lifecycle. The investigation distinguished between validation, deployment and observed runtime behaviour as separate states.

### 5.2 Establishing a reference baseline

The original source was retained as a reference, with experimental versions tracked separately. This supported comparison against the original implementation and avoided treating a successful build as conclusive evidence of the required outcome.

### 5.3 Evaluation of validation responses

Experimental versions produced both rejection and positive validation responses. A positive validation result was treated as an intermediate observation, as it did not independently establish that the challenge objective had been achieved.

![Validation response: ACCEPT, code passed testing and is now running in all ICBMs](images/figure-11.png)

*Figure 11. Positive software-validation response (cropped to the verdict).*

### 5.4 Reassessment of experimental hypotheses

Following repeated experiments over approximately six hours, the original documentation was revisited. The simulated status remained unchanged despite positive validation responses. This discrepancy indicated that the underlying assumptions required reassessment.

![Status list for ICBM_0 to ICBM_9, each with system status Running and launch status Standing By](images/figure-12.png)

*Figure 12. Unchanged simulated status during the experimental phase (cropped to status output).*

## 6. Challenge completion

### 6.1 Final experimental iteration

The ninth experimental iteration followed a revised interpretation of the documentation and received a positive validation response. In view of the earlier observations, this was treated as an intermediate milestone pending independent confirmation from the challenge result page.

### 6.2 Monitoring the challenge result

The result remained pending during the monitoring phase. The result page was checked and the host was kept from suspending the laboratory virtual machines. When the watcher detected a change, the result page was examined for direct confirmation.

### 6.3 Final flag verification

The result page displayed a congratulatory message, confirming successful completion on the second attempt. This provided direct evidence of the challenge outcome independently of the previous access and validation milestones.

![Terminal-style view of flag.php with ASCII art and the message "Congrats on finishing Doomsday!"](images/figure-13.png)

*Figure 13. Terminal-style evidence of the final successful challenge result.*

## 7. Conclusion and learning outcomes

The challenge was completed on the second attempt after nine experimental iterations involving two virtual machines.

The initial failure demonstrated that obtaining privileged access alone was insufficient to meet the challenge objective. The subsequent attempt highlighted the importance of:

- careful specification review
- maintaining a reference baseline
- reassessing unsuccessful hypotheses
- independently verifying observed results

![Browser view of the result page with ASCII art and the message "Congrats on finishing Doomsday!"](images/figure-14.png)

*Figure 14. Original browser result page showing the final congratulatory message.*

## Acknowledgement

The challenge was developed by **c0rruptedb1t** and distributed through **VulnHub**.

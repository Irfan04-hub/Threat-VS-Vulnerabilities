# Lab 1: Threat vs Vulnerability

- **Name:** MUHAMMAD IRFAN IZZATY BIN MANSOR
- **Student ID:** 52215226193
- **Group:** L01-B03
- **Subject:** Vulnerability Analysis (IKB21004 & IKB21403)

---

## Introduction

In cybersecurity, **threats** and **vulnerabilities** are two basic ideas that are often confused, but they mean different things. Knowing the difference is important in vulnerability analysis, because an organisation must first know *what could harm it* and *where it is weak* before it can protect itself properly.

This lab looks at 12 real-world scenarios and classifies each one as either a **Threat** or a **Vulnerability**, with a short reason for each answer.

---

## Definitions

**Threat**
A threat is anything that **can cause harm** to a system, data or organisation. It is the "attacker" or "danger" side. A threat can be:
- **Intentional:** hackers, ransomware groups, social engineers, malicious insiders
- **Accidental:** human mistakes, such as deleting important files by accident
- **Natural / environmental:** floods, fires, earthquakes, power failures

**Vulnerability**
A vulnerability is a **weakness or gap** in a system, process or people that a threat can take advantage of. It is the "weak point" side. Examples include:
- **Technical:** unpatched software, no input validation, no encryption
- **Configuration:** default passwords, public cloud storage, no MFA
- **Human / process:** no security training, poor account management

**Simple way to tell them apart:**
> A **threat** is *who or what* attacks. A **vulnerability** is *where* the attack gets in.
> Example: a burglar is the **threat**; an unlocked door is the **vulnerability**.

---

## Relationship Between Threat, Vulnerability and Risk

A threat on its own, or a vulnerability on its own, does not cause damage. **Risk** appears when a threat is able to exploit a vulnerability:

> **Risk = Threat × Vulnerability × Impact**

- If there is a threat but **no vulnerability**, the risk is low (e.g. hackers exist, but the system is fully patched and protected).
- If there is a vulnerability but **no threat**, the risk is also low, but the weakness should still be fixed because threats can appear at any time.
- When **both** exist, the organisation is at real risk.

Organisations usually **cannot control threats** (they can't stop hackers or floods from existing), but they **can reduce vulnerabilities**. That is why vulnerability analysis focuses on finding and fixing weaknesses.

---

## Scenario Classification

| No | Scenario | Category | Reasoning |
|:---:|---|:---:|---|
| 1 | A ransomware group encrypts all patient records in a hospital and demands payment in Bitcoin. | Threat | Ransomware attack — an external malicious actor actively causing harm to the organization. |
| 2 | A company's website login form does not validate user input, allowing SQL commands to be entered. | Vulnerability | Lack of input validation — a coding weakness that can be exploited through SQL injection. |
| 3 | A cloud storage bucket containing customer invoices is set to public access. | Vulnerability | Misconfiguration — sensitive data is exposed to anyone with the link. |
| 4 | Someone calls the IT helpdesk pretending to be the CEO and asks for an urgent password reset. | Threat | Vishing (voice phishing) — social engineering used to gain unauthorized access. |
| 5 | Employees have never attended any cybersecurity awareness training. | Vulnerability | Human weakness — untrained staff are more likely to fall for scams and attacks. |
| 6 | A flash flood damages the company's on-site data centre. | Threat | Natural threat — an environmental event that can destroy systems and data. |
| 7 | Administrator accounts can be accessed using only a password, without multi-factor authentication (MFA). | Vulnerability | Weak authentication — stolen passwords alone are enough to take over the account. |
| 8 | An attacker leaves malware-infected USB drives in the office car park, hoping staff will plug them in. | Threat | Baiting — a deliberate attack that uses curiosity to spread malware. |
| 9 | The office Wi-Fi router is still using the default username "admin" and password "admin". | Vulnerability | Default credentials — easily guessed login details that attackers can exploit. |
| 10 | A hacker on a café's public Wi-Fi intercepts traffic between users and websites. | Threat | Man-in-the-Middle (MitM) attack — actively eavesdropping on or altering communications. |
| 11 | The company's online shopping site uses HTTP instead of HTTPS. | Vulnerability | Unencrypted communication — data such as passwords and card details can be read in transit. |
| 12 | A former employee's account is still active three months after they resigned. | Vulnerability | Poor access management — unused accounts can be misused by the ex-employee or an attacker. |

**Summary:** 5 Threats (No. 1, 4, 6, 8, 10) and 7 Vulnerabilities (No. 2, 3, 5, 7, 9, 11, 12).

---

## Discussion

**1. Threats are actions or events; vulnerabilities are conditions.**
All the threats in this lab describe something *happening*: a ransomware group encrypting data, a caller pretending to be the CEO, a flood, an attacker leaving USB drives, a hacker intercepting Wi-Fi traffic. The vulnerabilities describe a *state* or *weakness* that already exists: no input validation, public cloud storage, no MFA, default passwords, HTTP, or an active ex-employee account.

**2. Threats and vulnerabilities often pair up.**
Many scenarios in the table connect to each other:
- **No security training (No. 5)** makes staff more likely to fall for **vishing (No. 4)** and **USB baiting (No. 8)**.
- **HTTP instead of HTTPS (No. 11)** makes a **Man-in-the-Middle attack (No. 10)** much more dangerous, because the stolen data is not encrypted.
- **No MFA (No. 7)** and **default credentials (No. 9)** make it easier for attackers such as a **ransomware group (No. 1)** to break in.
- **No input validation (No. 2)** is the weakness that an **SQL injection attacker** (a threat) would exploit.

This shows that fixing one vulnerability can protect against several threats at once.

**3. Not all threats come from hackers.**
Scenario 6 (flash flood) shows that **natural events** are also threats. Organisations need backups, offsite or cloud storage, and disaster recovery plans, not just firewalls and antivirus.

**4. Humans can be a vulnerability.**
Scenarios 4, 5 and 8 show that attackers often target **people** instead of technology. Social engineering works because people trust authority (the "CEO") or are curious (a free USB drive). Regular **security awareness training** is one of the cheapest and most effective controls.

**5. Many vulnerabilities are easy to fix.**
Most of the vulnerabilities found here can be fixed with simple actions:

| Vulnerability | Suggested Fix |
|---|---|
| No input validation (No. 2) | Use input validation and parameterised queries |
| Public cloud bucket (No. 3) | Set the bucket to private and review access permissions |
| No security training (No. 5) | Run regular cybersecurity awareness training |
| No MFA (No. 7) | Enable multi-factor authentication for all admin accounts |
| Default router password (No. 9) | Change default credentials immediately after setup |
| HTTP instead of HTTPS (No. 11) | Install an SSL/TLS certificate and force HTTPS |
| Active ex-employee account (No. 12) | Disable accounts as soon as staff leave (offboarding process) |

---

## Conclusion

This lab showed that a **threat** is the source of potential harm (attackers, social engineering, natural disasters), while a **vulnerability** is the weakness that allows that harm to happen (misconfiguration, weak authentication, lack of training, unencrypted communication). Out of the 12 scenarios, 5 were threats and 7 were vulnerabilities.

The key lesson is that organisations cannot stop threats from existing, but they **can reduce their risk by finding and fixing vulnerabilities**. This is the main purpose of vulnerability analysis: to identify weaknesses early, before a threat can exploit them.

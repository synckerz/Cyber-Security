# Cybersecurity Threat Assessment and Mitigation Plan for an AI-Powered University Learning Management System

## 1. Introduction and Business Scenario

This report examines a hypothetical university that uses an AI-powered Learning Management System (LMS). Students and lecturers use it to access course materials, submit assignments, view grades and communicate. An AI chatbot answers questions and suggests learning materials. As the system stores personal details and academic records, an attack could affect privacy and university activities.

## 2. Threat Assessment

Phishing is a major threat. Attackers may send fake university emails to trick students or staff into sharing passwords. A stolen account could let an attacker view private information or change academic records. This risk is high because phishing messages are common.

Weak passwords and poor access settings can also lead to unauthorised access. For example, a student might see information meant for a lecturer. Malware and ransomware are further risks. An infected assignment file could introduce harmful software, while ransomware could lock files and stop the LMS from working. A data breach could expose names, email addresses and grades. The AI chatbot creates another risk if users enter private details or if it can access more student data than necessary.

## 3. Mitigation Plan

The university should require multi-factor authentication (MFA) for students and staff. MFA asks users to confirm their identity in an extra way, so a stolen password alone is less useful. Firewalls should control network traffic, while an Intrusion Detection System (IDS) can help the IT team notice unusual activity.

Role-based access control (RBAC) should ensure that users only access information needed for their roles. Uploaded files should be scanned for malware, and software should be updated to fix known security problems. Backups should be stored separately and tested so the university can restore its service after an attack.

Sensitive data should be encrypted. AES-256 can protect stored data, while TLS 1.3 can protect information sent between users and the LMS. Encryption keys must be stored safely. An incident response plan should explain how staff report and manage an attack.

## 4. Legal, Ethical and Professional Considerations

Where GDPR applies, the university must have a lawful reason to use personal data, collect only what it needs and explain how the data is used. It must protect the information and report a personal data breach to the relevant authority within 72 hours when the law requires it.

ISO/IEC 27001 is not a law. It is an international standard that helps organisations manage information security. It can guide the university in identifying risks, setting security rules and reviewing its protection measures.

The university has an ethical duty to respect student privacy. Students should be told when AI tools use their information. The chatbot should not have unnecessary access to student records, and important decisions should be checked by a person. Staff should handle information responsibly and report security problems quickly.

## 5. Conclusion

The LMS supports learning, but phishing, weak access controls, malware, ransomware and data exposure could harm students and interrupt university services. MFA, firewalls, access controls, encryption, backups and staff training can reduce these risks. Regular reviews and responsible data use are also needed to keep the system safe.

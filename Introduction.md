[← Back to Home](Home) | [Next Section →](Objectives-and-Scope)
---

# Introduction

### Background of the Project
Phishing attacks have evolved into highly sophisticated cyber threats exploiting human psychology and weak security configurations. Threat actors leverage modern tactics to create context-aware phishing campaigns that easily bypass signature- and rule-based security systems. Attack vectors now heavily target SMS and personal email accounts.

### Motivation
The dynamic and polymorphic nature of modern attacks renders traditional anti-phishing mechanisms—such as static URL blacklists, regex-based filters, and signature matching—ineffective against zero-day exploits. Users are often left vulnerable to attacks that look identical to legitimate communications. 

### Existing System & Limitations
* **Static Detection Models:** Existing solutions rely on known blacklists, which fail against short-lived domains and dynamically generated URLs.
* **Latency in Detection:** Many security platforms perform post-delivery scans, providing alerts only *after* the end-user has engaged with the malicious link.
* **Limited Endpoint Integration:** Solutions are primarily gateway-based, lacking lightweight, real-time integrations for mobile SMS and desktop web browsers.

### Proposed Solution
"Trust Issues" is a real-time phishing detection and prevention framework designed for the end-user. It integrates a Chrome Extension for Gmail and a Flutter Mobile application for SMS. Instead of relying on static lists, it uses an Extra Trees Classifier for emails and Naive Bayes for SMS to assess the intent of a message. It also features a Neo4j-backed Community Graph to crowdsource threat intelligence and a Gemini API integration to educate users on why a specific message was blocked.
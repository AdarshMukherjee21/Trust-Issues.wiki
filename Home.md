[Next Section →](Introduction)
---

# Trust Issues 🚩
> *"In Cybersecurity, having Trust Issues is a good thing."*

🚀 **[Live Web Dashboard: trustissue.adarshmukherjee.com](https://trustissue.adarshmukherjee.com/)**



### Project Details
* **Project Title:** Trust Issues: Real-Time AI/ML-Based Phishing Detection and Prevention System
* **Team Member:** Adarsh Mukherjee - [GitHub Profile](https://github.com/AdarshMukherjee21)
* **Guide / Faculty Name:** Prof. Yogesh Haridas Jadhav
* **Project Domain:** Cybersecurity & Artificial Intelligence
* **Problem Statement ID:** 25159 (AICTE)

### Short Description
Trust Issues is a cross-platform security ecosystem (Flutter Mobile App & Chrome Extension) that detects phishing and social engineering attacks in real-time. By utilizing Machine Learning classifiers, LLM-based explainability (Gemini), and a Neo4j community threat graph, it catches zero-day threats across SMS, and emails before users are compromised.

### Problem Statement
Current anti-phishing ecosystems lack the technical adaptability required to mitigate emerging threats. Legacy tools rely on static rule-based engines and signature libraries that fail against dynamically generated URLs and polymorphic attack payloads. There is a need for a system that provides real-time, adaptive, and explainable threat detection to prevent credential harvesting and data breaches.

### Objectives
* Develop a dual-platform scanner (Mobile SMS + Web Gmail).
* Classify threats in real-time using Extra Trees Classifier and Naive Bayes models.
* Provide user-friendly, AI-generated explanations of detected threats.
* Build a crowdsourced "Trust Graph" to warn connected users about circulating phishing campaigns.

### Key Features
* **Multi-Channel Protection:** Chrome Extension for Gmail and a Flutter App for mobile SMS.
* **Explainable AI:** Integration with the Gemini API to break down *why* a message is dangerous.
* **Community Threat Graph:** Neo4j-powered network that maps relationships between users, threats, and senders.
* **Privacy-First Analysis:** Scans are processed securely via a centralized API (Railway) with state managed in Firebase.
[← Back to Introduction](Introduction) | [Next Section →](Literature-Survey)
---

# Objectives & Scope

### Project Objectives
* **Real-Time Classification:** Achieve sub-second inference latency for incoming SMS and email messages using ML models deployed on Railway.
* **Educational Explainability:** Integrate LLMs (Gemini) to convert raw ML confidence scores into readable, educational warnings for end-users.
* **Threat Propagation:** Utilize graph databases (Neo4j) to map relationships between malicious senders and users, enabling community-wide threat alerts.
* **Cross-Platform Accessibility:** Ensure the tool is accessible on both mobile devices (Android via Flutter) and desktop browsers (Chrome Extension).

### Scope of the Project
The project scope encompasses the development of the client-side applications (Flutter and Chrome Extension), the authentication and logging layer (Firebase), the threat intelligence network (Neo4j), and the core ML inference engine. It specifically targets SMS/RCS messages on mobile and Gmail interfaces on the web.

### Applications / Use Cases
* **Personal Device Security:** Everyday users scanning incoming text messages for banking fraud or delivery scams.
* **Web Email Filtering:** Users verifying suspicious emails directly within the Gmail DOM via injected UI components.
* **Community Intelligence:** Groups of peers benefiting from localized threat intelligence (if a peer flags a threat, the network is warned).

### Expected Outcomes
* An operational mobile application and browser extension.
* High detection accuracy for spam and phishing attempts.
* Real-time alerts with minimal impact on device performance.
* A visual graph interface demonstrating community threat mapping.
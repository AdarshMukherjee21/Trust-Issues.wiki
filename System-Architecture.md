[← Back to Literature Survey](Literature-Survey) | [Next Section →](Technologies-Used)
---

# System Architecture

![Architecture Diagram](images/[Trust_issues_arch.png](https://github.com/AdarshMukherjee21/Trust-Issues/blob/main/images/Trust_issues_arch.png)) 
*(Note: Upload your architecture diagram to a folder named `images` in this wiki or repository and update this link)*

### Master Architecture Blueprint

**1. Pillar A: Core Machine Learning Engine (The Classifiers)**
* **Hosting:** Railway API.
* **Models:** * **Email Model:** Dual-Vectorizer Extra Trees Classifier (ETC). Processes `subject` and `body` independently.
* **SMS Model:** Multinomial Naive Bayes trained on SMS syntax.
* **Function:** Receives text payloads, returns `1` (Spam) or `0` (Ham) with high precision.

**2. Pillar B: State, Auth & Routing (The Brain)**
* **Hosting:** Firebase.
* **Functions:**
    * **Auth:** Secure user logins (SDK for Flutter, REST API for Chrome Extension).
    * **History Ledger:** Cloud Firestore stores a transactional log of all scanned messages (`email_checks`, `sms_checks`, `ai_asks`).

**3. Pillar C: The Community Threat Graph (The Network)**
* **Hosting:** Neo4j Database.
* **Function:** Maps the community via nodes (Users, Threats, Senders) and edges (`REPORTED`, `SENT_BY`). Propagates warnings across user network clusters.

**4. Pillar D: The AI Suite (The Analyst)**
* **Integration:** Gemini API.
* **Function:** Real-time Spam Helper. Analyzes blocked messages to provide instant, educational breakdowns of the social engineering tactics used in the payload.
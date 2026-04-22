[← Back to Technologies Used](Technologies-Used) | [Next Section →](Implementation)
---

# Methodology & Data Flow

### Flow 1: The Standard Check (Real-Time Inference)
1. **Trigger:** User receives an SMS (Flutter) or opens an email (Chrome Extension).
2. **Request:** The client app securely fetches a fresh Firebase ID Token and sends the text payload to the Railway API.
3. **Inference:** The Extra Trees (Email) or Naive Bayes (SMS) model classifies the text.
4. **Logging:** The result (Spam/Ham) is displayed to the user and asynchronously logged to Cloud Firestore under the user's specific sub-collection.

### Flow 2: The Educational Breakdown (Explainable AI)
1. **Trigger:** User clicks "Ask AI" or "Details" on a flagged message.
2. **Analysis:** The client sends the raw message and the ML verdict to the Gemini API via the Railway backend.
3. **Response:** Gemini generates a breakdown of the specific social engineering tactics used (e.g., urgency, domain spoofing).
4. **Update:** The Firestore document is updated, replacing the generic "SPAM" label with a detailed categorization (e.g., "Phishing", "Bank Fraud").

### Flow 3: The Graph Warning (Community Intelligence)
1. **Trigger:** User explicitly clicks "Report Threat".
2. **Mapping:** The client sends the sender info and payload to the Neo4j backend.
3. **Traversal:** Neo4j creates a `[User] -[REPORTED]-> [Threat]` relationship.
4. **Alert:** A Cypher query triggers to find all connected friends, flagging the sender as malicious across the local trust network.
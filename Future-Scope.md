[← Back to Challenges](Challenges) | [Next Section →](Conclusion)
---

# Future Scope

### Technical Enhancements
* **On-Device Inference:** Transitioning the ML models to TensorFlow Lite to allow for offline, zero-latency scanning directly on the smartphone, eliminating privacy concerns regarding cloud data transmission.
* **Notification Scraping:** Expanding the Android permissions to include a `NotificationListenerService` to scan incoming WhatsApp, Telegram, and encrypted RCS messages before the user opens the application.
* **Automated Graph Pruning:** Implementing cron jobs to degrade the "Threat Score" of older nodes in Neo4j over time, ensuring the community graph prioritizes active, current campaigns.

### Product Extensions
* **Enterprise Dashboard:** Creating a Next.js portal for organization admins to view the Trust Graph of their employees to identify targeted spear-phishing campaigns.
* **Automated Retraining Pipeline:** Setting up pipelines to continuously feed user-reported false positives back into the Extra Trees Classifier to prevent model drift.
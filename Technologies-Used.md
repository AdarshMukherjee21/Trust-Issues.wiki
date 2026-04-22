[← Back to System Architecture](System-Architecture) | [Next Section →](Methodology)
---

# Technologies Used

### Frontend & Client Applications
* **Flutter & Dart:** For the cross-platform mobile application, handling local SMS querying and UI rendering.
* **JavaScript, HTML, CSS:** For the Chrome Extension, utilizing Service Workers (`background.js`) and DOM manipulation to inject scanners into Gmail.
* **GraphView (Flutter) & Vis-Network (JS):** For rendering the interactive, physics-based threat intelligence graphs.

### Backend & Machine Learning
* **Python:** Core language for ML model training and API development.
* **Scikit-Learn:** For building the Extra Trees Classifier and Naive Bayes models.
* **FastAPI / Flask:** For serving the ML models as RESTful endpoints.

### Database & Cloud Infrastructure
* **Firebase Authentication:** User identity management (SDK and REST implementations).
* **Cloud Firestore:** NoSQL database for logging user scan history and AI explanations.
* **Neo4j:** Graph database for mapping user connections and threat propagation.
* **Railway:** Cloud hosting platform for the Python ML inference API.
* **Google Gemini API:** LLM engine for generating contextual threat explanations.

## [[← Back to System Architecture](https://www.google.com/search?q=System-Architecture)](https://www.google.com/search?q=System-Architecture) | [[Next Section →](https://www.google.com/search?q=Methodology)](https://www.google.com/search?q=Methodology)

# Technologies Used

### Frontend & Client Applications

  * **Web Dashboard:** **Next.js** for building the responsive, front-facing analytics and management portal.
  * **Mobile Application:** **Flutter & Dart** for the cross-platform application, handling local SMS querying, device scanning, and UI rendering.
  * **Browser Extension:** **JavaScript, HTML, & CSS** (using **Manifest V3** architecture) utilizing Service Workers (`background.js`) and DOM manipulation to inject real-time scanners into environments like Gmail.
  * **Data Visualization:** **GraphView** (Flutter) and **Vis-Network** (JS) for rendering interactive, physics-based threat intelligence graphs.

### Backend Architecture & APIs

  * **Backend Framework:** **FastAPI** for high-performance routing and serving the ML models as secure RESTful endpoints.
  * **Core Language:** **Python** for ML model training, API development, and data processing.
  * **Tunneling:** **ngrok** to securely expose local FastAPI routes during development and testing.

### Artificial Intelligence & Machine Learning

  * **Machine Learning Framework:** **Scikit-Learn** for building the core predictive models.
      * **Email Classification:** ECT Model (Extra Trees Classifier).
      * **SMS Classification:** Naive Bayes.
  * **Generative AI:** **Google Gemini API** serving as the LLM engine to generate natural language, contextual explanations for detected threats.
  * **Prompt Engineering:** **DSPy** utilized to structure, constrain, and optimize the Gemini model's outputs, ensuring explanations remain consistent and "stick" to the required format.

### Database & Cloud Infrastructure

  * **Identity Management:** **Firebase Authentication** (SDK and REST implementations) for secure user login and session management.
  * **Document Database:** **Cloud Firestore** (NoSQL) for logging user scan history, system metrics, and AI-generated explanations.
  * **Graph Database:** **Neo4j** for mapping complex user connections, entity relationships, and threat propagation pathways.
  * **Cloud Hosting:** **Railway** for reliable cloud deployment of the Python ML inference API.
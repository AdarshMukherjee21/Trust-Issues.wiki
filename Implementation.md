[← Back to Methodology](Methodology) | [Next Section →](Results)
---

# Implementation

**Repository Link:** [Insert your GitHub Repo Link Here]

### Mobile App Structure (Flutter)
* `lib/services/`: Contains isolated business logic.
  * `prediction_service.dart`: Handles HTTP requests to Railway and Firestore logging.
  * `community_service.dart`: Handles Neo4j graph data fetching.
  * `login_new_acc_service.dart`: Centralized Firebase authentication.
* `lib/pages/`: Contains UI screens (Profile, My Checks, Community Graph).
* `lib/components/`: Reusable widgets like the expanding `MessageTile`.

### Browser Extension Structure (Chrome)
* `manifest.json`: Configures permissions and content scripts.
* `background.js`: Service worker handling secure API calls to Railway and Firestore REST API (includes ID token refresh logic).
* `content.js`: Injects the custom "Scan Threat" UI directly into the Gmail DOM.

### Key Implementation Details
1. **Token Management:** The Chrome extension relies on the `securetoken.googleapis.com` REST endpoint to continuously refresh access tokens for secure Firestore writes.
2. **WebView Bridging:** Due to native Flutter limitations with physics-based graphs, the mobile app uses `webview_flutter` to inject a customized `vis-network` JS environment, allowing for a 60fps draggable Neo4j community graph.
3. **State Management:** The UI uses strict enums (`MlState.idle`, `loading`, `done`, `explaining`) to prevent race conditions during asynchronous ML and LLM network calls.
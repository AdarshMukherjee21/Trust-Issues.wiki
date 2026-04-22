[← Back to Methodology](Methodology) | [Next Section →](Results)
---

# Implementation


### Mobile App Structure (Flutter)
* `lib/services/`: Contains isolated business logic.
  * `prediction_service.dart`: Handles HTTP requests to Railway and Firestore logging.
  * `community_service.dart`: Handles Neo4j graph data fetching.
  * `login_new_acc_service.dart`: Centralized Firebase authentication.
* `lib/pages/`: Contains UI screens (Profile, My Checks, Community Graph).
* `lib/components/`: Reusable widgets like the expanding `MessageTile`.

### Web Dashboard Structure (Next.js)
* `app/` (or `pages/`): Handles the routing for the main web interface, providing a top-down view of user statistics, recent scans, and global threat metrics.
* `components/`: Contains reusable React components for data visualization (charts, stats cards) and the interactive community threat graph.
* **Integration:** Connects to Firebase to pull real-time logs from the `sms_checks` and `email_checks` collections, providing users with a comprehensive desktop view of their security posture.

### Browser Extension Structure (Chrome)
* `manifest.json`: Configures permissions and content scripts.
* `background.js`: Service worker handling secure API calls to Railway and Firestore REST API (includes ID token refresh logic).
* `content.js`: Injects the custom "Scan Threat" UI directly into the Gmail DOM.

### Key Implementation Details
1. **Unified Ecosystem:** The Mobile App, Chrome Extension, and Web Dashboard all read and write to the exact same central Firebase and Neo4j architectures, ensuring a seamless cross-platform threat intelligence network.
2. **Token Management:** The Chrome extension relies on the `securetoken.googleapis.com` REST endpoint to continuously refresh access tokens for secure Firestore writes, bypassing standard 1-hour expiration limits.
3. **WebView Bridging:** Due to native Flutter limitations with physics-based graphs, the mobile app uses `webview_flutter` to inject a customized `vis-network` JS environment, allowing for a 60fps draggable Neo4j community graph identical to the web dashboard.
4. **State Management:** The UI uses strict enums (`MlState.idle`, `loading`, `done`, `explaining`) to prevent race conditions during asynchronous ML and LLM network calls.
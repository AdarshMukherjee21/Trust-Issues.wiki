[← Back to Results](Results) | [Next Section →](Future-Scope)
---

# Challenges & Limitations

### Development Challenges
1. **RCS Message Visibility:** Modern Android devices use encrypted RCS databases for messaging, which standard `Telephony` plugins cannot read. This required pivoting to notification-listener architectures for real-time interception.
2. **Chrome Extension Authentication:** Unlike mobile SDKs, Firebase REST APIs require manual management of `refreshTokens` and `idTokens`. Sessions would expire after 1 hour, requiring custom background scripts to exchange tokens before writing to Firestore.
3. **Graph Rendering Performance:** Native Flutter graph libraries lacked continuous physics engines. This was solved by bridging a Javascript physics engine (`vis-network`) into a Flutter WebView for a smooth user experience.

### System Limitations
* **Local Processing:** Currently, ML inference requires a network call to the Railway API. If the user is offline, the core ML engine cannot classify new threats.
* **Privacy Trade-offs:** To analyze messages, payloads must be sent to a centralized server, which requires strict privacy policies and ephemeral data handling.
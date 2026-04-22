[← Back to Objectives](Objectives-and-Scope) | [Next Section →](System-Architecture)
---

# Literature Survey & Related Work

### Summary of Existing Paradigms

1. **Signature-Based Detection Systems**
   * *Overview:* Traditional antivirus and gateway filters use cryptographic hashes and static blacklists to identify known threats.
   * *Limitation:* Easily bypassed by zero-day attacks, URL obfuscation, and homoglyph attacks. Fails completely against novel, generated text.

2. **Heuristic and Rule-Based Scanners**
   * *Overview:* Systems like SpamAssassin use predefined regex rules and scoring systems to evaluate email headers and bodies.
   * *Limitation:* Requires constant manual updating of rules. Threat actors can easily reverse-engineer the rules to craft payloads that score just below the threshold.

3. **Cloud-Based Enterprise Gateways (e.g., Proofpoint, Mimecast)**
   * *Overview:* Highly accurate, enterprise-grade ML filtering.
   * *Limitation:* Expensive, enterprise-only, and rarely protects the user's personal SMS or personal webmail effectively at the edge.

### The "Trust Issues" Advantage
Unlike legacy systems, Trust Issues moves the detection to the "Edge" (browser and mobile app) while utilizing centralized ML models. Furthermore, it uniquely combines pure ML classification with **Generative AI explainability**, solving the "black box" problem of traditional ML filters by explicitly telling the user *why* an attack is dangerous.
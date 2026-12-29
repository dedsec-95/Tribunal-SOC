Tribunal SOC: a security operations prototype that argues both sides

Most alert tools give you a score. Tribunal SOC shows the argument behind it: the case that an incident is an attack, the case that it's benign, and the events supporting each point. A human then makes the call.

⚖️ Two-sided triage with transparent, rule-based scoring
🔎 6 detection rules mapped to MITRE ATT&CK
🔗 Related alerts grouped into incidents by shared user, host or source IP
📜 Hash-chained investigation ledger that detects edits to past records
🛠️ Response approvals that require a name and reason, with undo for reversible actions (simulated)
🔍 Keyword hunting that produces SPL, KQL and Sigma snippets
🧠 Optional incident summaries from a local Ollama model
🔐 Self-hosted Python, with no packages to install

It's an early prototype for learning and demos, not for production. It has no login or live connectors, and response actions don't touch real systems.

Inspired by AiSOC, with its code written separately.

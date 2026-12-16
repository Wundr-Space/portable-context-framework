# PCF Personal v0.1
Status: proposed implementation baseline, 15 December 2026.
Mission: user-owned portable context, not another chatbot. First pilot: founder, using synthetic data until security gates pass. Seven engineering days is a timebox, not a promise.
## Scope
Single-owner vault; spaces Personal, Work, Projects, Reflections; manual CRUD; ChatGPT conversations.json import; optional explicitly consented extraction; review inbox; search; scoped MCP read/propose; access management; audit; versioned JSON export/reimport. No billing, teams, mobile native, automatic provider sync or public production launch.
## Demo
Import synthetic conversation export, approve a preference and project decision, connect two independent MCP clients, retrieve the same approved facts, propose a correction from client B, approve in UI, verify client A sees revision. Revoke B and verify denial. Export and restore to fresh instance.
## Success
Two clients pass demo; zero unauthorised disclosures in negative tests; 5 useful retrievals during pilot week; owner can inspect provenance and export without provider dependency. Track retrieval relevance on 20 labelled queries, target 80% top-5 recall. Do not claim automatic memory injection or universal provider compatibility.
## Delivery
D1 baseline/hardening; D2 core/auth; D3 import/review; D4 UI/search; D5 MCP; D6 security/CI; D7 demo. If time slips defer semantic search and external extraction before security or portability.

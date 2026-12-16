# UX specification
Responsive accessible web app, keyboard navigation, WCAG 2.2 AA target. Calm neutral design, no chat interface.
1. Onboarding: explain ownership, storage location, limits; create default spaces; choose manual entry or import.
2. Home: space cards, pending review count, recent context, connected agents, search. Empty state with add/import.
3. Space/detail: filter kind/tag/status; title, text, provenance, dates, revision, sensitivity; edit/archive/delete with confirmation; conflict state.
4. Import wizard: select conversations.json or PCF JSON, validate, preview/select conversations, optional extraction consent, progress/errors, review queue. No automatic publication.
5. Review inbox: candidate and source excerpt side by side; edit/approve/reject; show conflicts; no bulk approve restricted content.
6. Agents: create named connection, select spaces and read/propose rights, restricted opt-in, expiry; show token once if applicable; copy setup instructions; revoke with downstream-retention warning.
7. Audit: time, agent, operation, space, outcome; no content in logs.
8. Settings/export: select spaces, include restricted explicitly, download JSON, restore preview, delete vault. Show loading, empty, validation, denied and network failure states. Test at 390px and desktop.

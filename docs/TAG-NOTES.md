Desktop 0.1.61 — auto-release: every update to main ships a release.

Changes since v0.1.60-desktop (the MCP v2 Phase-6 release):

- feat(api): the explicit X-Hibana-Client: desktop attribution header rides every round-trip the client's do() builder dispatches (MCP v2 §12.2) — the journal's "You (desktop)" rows now arrive explicitly attributed; the Go-http-client UA fallback stays as the belt for earlier builds; pinned by TestXHibanaClientHeader
- test(sync): the hard-delete-never-arrives probe pair — TestPullAgentHardDeleteLosesRow (the engine lane: the agent's V8 hard delete never arrives as an event; the next conditional pull's live 200 + the mirror's full-replace simply drop the row, the 304 skip contract stable on both sides) + scripts/probe-harddelete.mjs (the island lane, 20/20 ALL PASS on the real island bytes: the owner's exact scenario — the agent hard-deletes server-side, the sync round lands the loss, the board just loses the row; the settled 304 round claims nothing; the second delete empties the board cleanly; the row-in direction lands on the FA/RTL dark board)
- chore(island): the MCP v2 Phase-6-close re-pin ritual — 47e70cf2/0.4.1.63 -> 53315f85/0.4.1.65 (the web's Phase-5 close), a key-additive-zero move: all 56 web-copied island files byte-identical (the sync + --check run twice + the checksums' only two diffs are the generated pin-carriers web-ref.json + desktop-settings.js's version stamp); the desktop.yml WEB_REF/WEB_VERSION twins moved together (DT-1); the probe family re-run green (harddelete, refresh, settings, login, logout)

Embedded web island: hibana-source 53315f85 (v0.4.1.65). Sign in with your hibana.ir account; once you sign in, the kanban loads, and a live session boots straight to the board. See checksums.txt.

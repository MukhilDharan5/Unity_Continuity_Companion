# Repository scope

Unity Continuity Companion owns the Firefox extension, its browser-side domain behavior, tests and packaging. The project is in `firefox-session-continuity/`; keep its `node_modules`, isolated test profiles and runtime downloads out of Git. The existing extension-level `.gitignore` covers those paths.

Unity Linux and Unity Windows own their respective native messaging hosts. The browser extension can be developed and used locally without those source checkouts. Its optional `test:unity` test requires built Linux daemon/CLI binaries and uses an isolated daemon and Firefox profile. Set `UNITY_LINUX_ROOT` to select a non-sibling Linux checkout.

The extension remains under the original repository license. Its stable extension identifier, browser storage namespace and permission model are preserved. Mozilla signing/publication has not been performed by the repository split. See the extension's [native-host contract](../firefox-session-continuity/docs/NATIVE-BOUNDARY.md) and [verification record](../firefox-session-continuity/docs/VERIFICATION.md).

# Unity Continuity Companion

The Firefox extension repository for [Unity](https://github.com/MukhilDharan5/Unity). It owns browser session continuity: page checkpoints, media/reading positions, browser-local storage, restoration and extension permissions.

![Firefox Session Continuity settings](firefox-session-continuity/docs/screenshots/options.png)

The screenshot shows the extension settings with no saved browsing context.

The extension source, build tools, packages and tests live in [firefox-session-continuity](firefox-session-continuity/README.md). Run its Node/pnpm build and test commands from that directory. It works locally without a desktop Unity service. Optional native integration supports the compatible Linux and Windows hosts; those host implementations stay in their respective platform repositories.

Browser/native continuity is part of [Unity Advanced](https://github.com/MukhilDharan5/Unity/blob/main/docs/advanced.md). [Unity Core](https://github.com/MukhilDharan5/Unity/blob/main/docs/core.md) remains the communication layer; browser capture, storage, permissions and restoration are not Core responsibilities. The repository split does not add new tier-specific builds or security guarantees.

See [scope and dependencies](docs/repository.md), the extension's [installation and limitations](firefox-session-continuity/README.md), and [native-host contract](firefox-session-continuity/docs/NATIVE-BOUNDARY.md). The optional Linux integration test defaults to an adjacent `Unity_Linux` checkout; set `UNITY_LINUX_ROOT` for a different location.

## Related repositories

| Repository | Purpose |
| --- | --- |
| [Unity](https://github.com/MukhilDharan5/Unity) | Documentation and feature tiers |
| [Unity Linux](https://github.com/MukhilDharan5/Unity_Linux) | Linux service, app and Firefox native host |
| [Unity Windows](https://github.com/MukhilDharan5/Unity_Windows) | Windows service, app and Firefox native host |
| [Unity Android](https://github.com/MukhilDharan5/Unity_Android) | Android connectivity companion |
| [Unity Phone](https://github.com/MukhilDharan5/Unity_Phone) | Android and Linux Phone apps |
| [Unity Messages](https://github.com/MukhilDharan5/Unity_Messages) | Android and Linux SMS apps |

The extension can restore browser sessions locally without a Unity host. When native integration is enabled, the platform-specific Linux or Windows host carries messages to the paired Unity devices. The [Unity hub](https://github.com/MukhilDharan5/Unity) links to the separate [Gallery](https://github.com/MukhilDharan5/Unity_Gallery) and [WellBeing](https://github.com/MukhilDharan5/Unity_WellBeing) apps; [Context Engine](https://github.com/MukhilDharan5/Unity_Context_Engine) and [Automation Engine](https://github.com/MukhilDharan5/Unity_Automation_Engine) have separate repositories.

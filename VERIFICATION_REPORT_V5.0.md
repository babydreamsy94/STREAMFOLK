# StreamFolk v5.0 release verification

Prepared October 5, 2026. Stable target: **Streamer.bot 1.0.7**.

**Scope:** The Windows and Linux/Wine main imports, optional Diaper Check imports, and migration imports in the October package are byte-for-byte identical to the corresponding `.sb` files in the [GitHub `v5.0` tag](https://github.com/babydreamsy94/STREAMFOLK/tree/v5.0). The [September report](VERIFICATION_REPORT.md) covers a separate, earlier build. References to documentation files below describe the October archive's layout.

## Results

| Check | Result |
| --- | --- |
| Main package, per platform | 30 actions, 31 C# modules, 16 commands, 2 blocking queues, 1 disabled timer |
| Optional Diaper Check | 1 action, 1 C# module, 1 disabled command |
| Upgrade utility | 2 manual actions, 1 shared C# source, 44 mapped globals |
| .NET Framework 4.8 compatibility compilation | 32 operational modules + utility pass, using reference assemblies and documented CPH test doubles |
| Global API inventory | 134 call sites resolve to `streamfolk.analytics.*`, using persisted storage |
| Differential/workflow and migration simulations | 1,410 assertions pass |
| Public defaults/broadcaster authorization | 22 assertions pass |
| Package structure, source matching, wiring, links, privacy | 517 checks pass |
| Report model declarations | Same property names, types, and order as the completed migration |
| Windows/Linux | Same logic and IDs; platform label and reference-path casing differ |
| Native application/live integrations | Not run in this environment |

## Source and format

Operational code comes from the completed `StreamFolk-Analytics-Migration.zip`, with the public changes listed in CHANGELOG.txt. The layout was checked against the GitHub repository at commit `92c1433d4f0c0f96781af6378e07964e55ad6020`.

The exports were assembled programmatically using the stable v1.0.7/schema-24 envelope from the existing public release. The envelope's `exportedFrom` field identifies that stable template; it is not evidence of a native re-export performed here. Both minimum-version gates are explicitly 1.0.7. The supplied working source originally came from an alpha export; no alpha-only feature or minimum-version requirement was carried into the public target.

## What the tests establish

The compatibility compiler uses Microsoft .NET Framework 4.8 reference assemblies and Newtonsoft.Json, with CPH methods modeled as test doubles. This validates C# compilation/framework use and the modeled API signatures. It is **not compilation against downloaded Streamer.bot 1.0.7 binaries**, nor a native import test.

Workflow simulations compare public behavior with the completed migration's earlier logic after normalizing test identity/configuration and reversing the namespace mapping in the independent baseline. Explicit expectations check subscription totals, gift-bomb deduplication, gifter labels, unique chatters, 50% attendee-overlap retention, archive deduplication, period reports, reset data types, corrupt attendance handling, and migration conflicts/types/idempotency. Public tests check a different connected broadcaster, reject unauthorized/disconnected resets, verify that chat management and SMS default off, and exercise both blank and configured Stream Deck IDs.

Twitch/Stream Deck/SMTP are offline doubles. The test-only runtime uses a fixed clock/random seed, redirects report files to a temporary folder, suppresses SMTP, and simulates the live-status lookup. None of those substitutions are in the delivered source. No live messages or emails were sent.

Package checks decode every `.sb`, compare embedded code with readable and compiled source, inspect command/action/timer/queue links, verify the single welcome route and support-event bindings, and search both decoded exports and plain files for the original private configuration values. Original private exports, credentials, live histories, and test baseline source are not included.

The main package contains no saved community data, and the copy utility is manual. Upgrading an existing install still requires reviewing matching IDs and stopping old duplicate trackers.

## Local acceptance check

1. In a backed-up installation of **Streamer.bot 1.0.7 stable**, import one platform main package and compile every Execute C# sub-action. Confirm the documented resources and disabled defaults.
2. Connect/configure the broadcaster, bot exclusions, optional rewards, and messages. Enable Start/End and the desired commands.
3. Run a short controlled stream. Confirm one first-chat welcome, duplicate attendance suppression, Present Viewers behavior, support attendance/gifter handling, chat totals, and the saved final summary/archive.
4. Generate the three period reports. Check a GUI reading the generated files; a direct-global GUI must use the mapping.
5. If used, separately test configured pinning, reward refunds, Stream Deck keys/timer, and SMS delivery. Linux/Wine imports and live behavior require testing in that Wine prefix.

The original user-confirmed live test covered the earlier personal migration, not this newly sanitized public import. No claim of universal or live-certified compatibility is made.

Official references checked: [stable changelog](https://streamer.bot/changelogs/v1.0.7), [download page](https://streamer.bot/downloads), [connected broadcaster](https://docs.streamer.bot/api/csharp/methods/twitch/user/twitch-get-broadcaster), [pin duration](https://docs.streamer.bot/api/csharp/methods/twitch/chat/twitch-update-pinned-message-duration), and [Linux/Wine guidance](https://docs.streamer.bot/get-started/installation/linux).

## Documentation correction

The root, Windows, and Linux changelogs now preserve the original v4.1 changelog, including its banner, formatting, and all earlier release entries. Only a v5.0 release-summary block and detailed v5.0 entry were inserted. Removing those two new blocks reproduces the original bytes exactly; no historical line was changed or deleted.

All three READMEs were checked against the v5.0 imports for version, namespace, resource counts, platform filenames, upgrade instructions, and local links. No C# source or import file changed during this correction. See `Verification/documentation-checks.json`.

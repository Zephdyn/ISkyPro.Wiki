# 2.2.0-preview.1

Release date: in development (not yet released)

This preview makes the WebUI easier to use on phones and in small windows. You can view plugin
details and read bot messages on a narrow screen, and save each settings panel independently.

## 🎨 Experience

- On phones and in short windows, the sign-in page hides the artwork. Scroll down to see the
  full form after expanding the QQBot setup guide or advanced OneBot options.
- On wide screens, the plugin list and details scroll independently. On a phone, tap a plugin
  to see its details. Going back keeps your filters and returns you to the selected plugin.
- The dashboard leaves more room for recent logs. On phones, conversation and message fields
  stack so you can open a conversation, check the sender and read message details without scrolling sideways.
- Both themes use text labels for connection status, log levels and message direction.
  Keyboard focus stays on the selected log category as you switch between categories.
- About shows the latest bundled changelog entry by default. Choose an earlier release or
  “All versions” and keep that selection when switching languages.

## 🐛 Fixes

- Repeated starts no longer launch duplicate plugin processes. Disabling a plugin during startup takes effect, and old messages stay out of the replacement instance.
- A failed queued reply no longer blocks later QQBot or OneBot replies. OneBot also routes commands and replies under the account learned from the connection and reports rejected sends.
- Canceling a save preserves existing preferences. Clearing messages at logout also covers messages waiting to be stored.
- Plugin details show queue delays and pending calls. You can retry a V1 stop when the host has not confirmed it.
- Fixed an issue where some ISky v1 settings windows could not find the main plugin, preventing
  users from enabling, disabling or reloading extensions.
- Fixed a crash that could occur when an ISky v1 plugin host exited after disconnecting from ISkyPro.
- Fixed data file lookups for ISky v1 plugins in Chinese installation paths and after a change
  to the working directory.
- Refresh on the Logs page reloads the current category or conversation and keeps your filters
  and place in the conversation list.
- If an update check fails, the previous download button disappears. The bundled changelog remains available.

## ♻️ Compatibility

- Existing configurations and plugins continue to work. Runtime, log retention and network
  settings now save separately. Switching groups keeps edits on the page. Save each panel
  you changed before leaving.

[SDK changelog](/en/changelog/sdk/v2-2-0-preview-1.md)

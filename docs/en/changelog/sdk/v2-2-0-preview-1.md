# 2.2.0-preview.1 SDK

Release date: 2026-12-19

Protocol version 2 is unchanged. Existing plugins can keep their current SDK.

## Changes

- The C#, Python, Node.js and Go runtimes finish admitted callbacks before acknowledging shutdown. The host also handles earlier SDKs that acknowledge stop first.
- The host accepts Go message parts regardless of field order. The Go SDK writes the discriminator first for older hosts.
- OneBot send and recall results may include `retcode`, `error` and `pending`. A confirmed send includes `messageId` when the platform provides one. An asynchronous acceptance is pending until confirmed by the platform.
- Message subscriptions, command scopes, ordering and overflow policies now take effect. Review [event routing](/en/plugins/events) if your manifest sets these options.

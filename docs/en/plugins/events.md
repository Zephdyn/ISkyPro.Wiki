# Events

Plugin SDK v2 events provide both normalized fields and the full `rawPayload`. Normalized fields are for routine development. `rawPayload` is available for QQ platform fields that are new or not yet modeled.

## Event Types

QQBot and OneBot both emit `message.created`. Set `eventSubscriptions` to this event type.
Empty or omitted `botAccountIds` and `conversationIds` match all accounts and conversations.
Within a subscription, both constraints apply. A match on any subscription is sufficient.
Commands match normalized text. Use `conversationScopes` to limit them by `conversation.type`.

Observer and command handlers run in order within an account and conversation by default.
Set `allowSameConversationConcurrency` to true to allow parallel callbacks in the same conversation.
When the waiting queue reaches `queueCapacity`, `reject-new` refuses the incoming event and
`drop-oldest` removes the oldest waiting event. `warn-only` logs a warning and allows a burst
up to twice the configured capacity. Further events are refused until space becomes available.

Common fields:

- `eventId`: framework event ID.
- `eventType`: event type; currently `message.created`.
- `bot`: bot account context.
- `conversation`: conversation type and target ID.
- `sender`: sender ID, member ID, display name, and related fields.
- `message`: message ID, content, attachments, and mentions.
- `messageReference`: reference used for delayed passive replies.
- `rawPayload`: complete QQBot payload.

## Group Messages

Common QQBot event: `GROUP_AT_MESSAGE_CREATE`. Once ISkyPro receives a group
message event it is mapped to a message event with `conversation.type` set to
`group` and `messageReference.targetType` set to `group`. Reply with the
event-bound `message.ReplyAsync(...)` (the underlying method is `messages.reply`);
you never pass `messageReference` manually.

## Media and Mentions

For QQ media messages (image/video/voice/file), `message.attachments` is filled
with one entry per file (`url`, `content_type`, `size`, ...). Users mentioned in
guild messages are filled into `message.mentions` (`id`/`username`). OneBot
voice/video/file segments are mapped the same way. Both arrays are empty for
plain-text messages; `rawPayload` keeps the complete original fields (for
example attachment dimensions and file names).

## C2C Messages

C2C messages are usually mapped as `conversation.type = "c2c"`. Replies still use
the `messageReference` from the event. Active messages require the `messages.send`
permission in the plugin manifest and remain subject to platform permissions.

## Guild Messages

Guild messages usually include guild and channel context. Plugins should inspect
`conversation.guildId`, `conversation.channelId`, and `rawPayload` from the
actual event.

## Guild Direct Messages

Guild direct messages and C2C messages are different target types. Do not infer
the target only from text content; read `conversation.type` and
`messageReference.targetType`.

## Development Advice

- Prefer `messageReference` for normal replies.
- Read `rawPayload` when you need newly added QQ platform fields.
- Return the ACK first, then run long work asynchronously inside the plugin.
- Command plugins should use command names and prefixes from the manifest to avoid duplicated responses from multiple plugins.
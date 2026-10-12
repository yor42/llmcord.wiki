## Starting and continuing scenes

- Mention the bot in a bound channel, reply to a saved character webhook message, or run `/summon` with a prompt. These are explicit invitations.
- Replying to an older character message follows that message's saved parent chain. Later messages on the other branch are excluded. The bot does not need Discord's visually nested replies for its character lines; it stores the parent message IDs internally.
- A new invitation may include up to 12 recent human messages from the previous 10 minutes. A current-branch reply can also use intervening group messages. `/scene reset` prevents the next invitation from using earlier nearby context.
- The director chooses one or more speakers from the active cast. Each chosen character receives a separate sequential model call, so later speakers can react to lines already posted in the turn.
- Character lines use webhooks with the character name and PNG avatar when present. If the bot cannot manage webhooks or a channel has reached its webhook limit, it reports the failure in the channel.

Ambient mode is off until an administrator enables it in a channel. It waits for two new human messages and a 120-second channel cooldown by default. Then a simple rule (English and Korean, no model call) decides whether a character joins in. It counts as an invitation when a message names a character in the cast ("Luna, …", "루나야"), asks the room ("what do you think?", "anyone?", "어떻게 생각해?", "너는?"), or reacts with a question or a laugh right after a character spoke. A member whose favorite is available is also answered when they ask a question. Plain chat stays silent and costs nothing; when the rule invites, at least one character answers. Check explicit turns before enabling ambient mode.

Text attachments are read up to the configured size and added to the turn. Image attachments are bounded by count and size and need an image-capable dialogue model. Other attachment types are rejected. Long character lines are split into Discord-safe message chunks.

## Conversation participants

Human messages sent to the model include the speaker's Discord display name and stable user ID. Names are saved with each message, so two members sharing a nickname remain distinct and a renamed member keeps the same identity. Mentioned users are identified separately from the person speaking. This is ordinary conversation attribution; world/channel guidelines still supply the roleplay setting.

Recent human chat observed before a bot turn is kept with that branch and included in later replies and summaries, within the configured context and retention limits. Rewinding to an earlier reply excludes later participants and messages. Identity guidance also applies to custom prompt presets; `{{user}}` means the current speaker.

Older saved messages from before this feature retain their user IDs; historical display names that were never recorded cannot be recovered. Speaker names and mention metadata expire with conversation history. Personal facts remain scoped to the consenting user ID and character.

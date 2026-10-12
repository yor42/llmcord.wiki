| Symptom | Check |
| --- | --- |
| Discord rejects the OAuth callback | `WEB_BASE_URL` and the registered redirect URI use the same exact HTTPS hostname and `/auth/callback` path. |
| Dashboard says administrator permission is required | Sign in with a Discord account that is an administrator of that server. |
| Dashboard shows no Discord channels | Confirm the bot token in `.env` and that the bot is in that server. |
| Login works, then a restart signs you out | Sessions live in the web process's memory; sign in again. |
| Character response reports a webhook problem | Give the bot Manage Webhooks in that text channel and check its webhook capacity. |
| An I Doubt It table closes at once naming thread permissions | Give the bot Create Public Threads and Send Messages in Threads in that game channel. |
| Model requests cannot reach Ollama | Check `base_url` from inside the bot container and Ollama's listening address. |
| A book entry never activates | Check that the book is enabled for this world or hub or bound to the channel, its keywords match, and its rule has no SillyTavern-only warning. |
| Bot never speaks ambiently | Check the channel's ambient toggle, current cast, two-message threshold, cooldown, and whether the message counts as an invitation (a cast name, a question to the room, or a follow-up right after a character spoke). |

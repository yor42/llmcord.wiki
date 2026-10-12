Create three Discord text channels such as `#world-a`, `#world-b`, and `#hub`. As a server administrator:

1. Run `/admin space create` three times: worlds `A` and `B`, then hub `Hub`.
2. Run `/admin space bind` in any channel, choosing each Discord channel and its matching world or hub.
3. Run `/admin space link_world` twice to link `A` and `B` to `Hub`.
4. Import a V2/V3 card with `/admin character import`, choosing its home world. The [example cards](https://github.com/yor42/llmcord/tree/main/examples/cards) are small JSON samples.
5. Use `/admin cast default` in each channel to choose its default cast. The `characters` option takes comma-separated names; the server sets the maximum cast size (default 5), and at most 3 characters answer one message.
6. Mention the bot or reply to a character line in a bound channel. Use `/context` after a response to inspect the saved lore and memory references.

Members can use `/cast set`, `/cast add`, and `/cast remove` to adjust the active cast, or `/summon` to invite one eligible character for a turn. See the [server guide](Worlds-Hubs-and-Casts) for the complete command map. Leave ambient mode off until explicit turns work in a private test channel.

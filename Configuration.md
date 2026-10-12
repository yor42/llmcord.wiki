| Setting | Meaning |
| --- | --- |
| `discord.token_env` | Name of the environment variable containing the bot token; defaults to `DISCORD_BOT_TOKEN`. |
| `discord.development_guild_id` | Optional server ID for fast development command sync. |
| `database_path` | SQLite file used by the bot, dashboard and migration (`LLMCORD_DATABASE_PATH` overrides it). |
| `history_retention_days` | Age limit for stored conversation text and response traces; default `90`. |
| `models.dialogue` | Profile used for character lines and image descriptions. |
| `models.director` | Profile used for structured speaker selection. |
| `models.memory` | Profile used for summaries and structured fact extraction. |
| `models.profiles.<name>.provider` | `openai`, `anthropic`, or `compatible`. |
| `models.profiles.<name>.model` | Provider-specific model ID. |
| `models.profiles.<name>.context_tokens` | Approximate context window used for prompt budgeting; a whole number of at least 1. |
| `models.profiles.<name>.supports_images` | Enables bounded image attachments for dialogue. |
| `models.profiles.<name>.api_key_env` | Environment variable holding a cloud provider key. |
| `models.profiles.<name>.base_url` | OpenAI-compatible endpoint URL, or an optional OpenAI API override. Ignored for `anthropic` profiles. |
| `models.profiles.<name>.timeout_seconds` | Seconds a model request may wait for data (first token or next chunk) before failing; a stream that keeps sending is not cut off. Default `120`; raise it for slow local models, where prompt processing before the first token counts. |
| `models.profiles.<name>.max_retries` | Automatic retries after a failed or timed-out request; default `1` (`0` disables; consider `0` for slow local models so a slow request is not repeated). |

Operators can also edit profiles and roles on the dashboard (**Bot settings → Backend**, see the [admin console guide](Dashboard-Overview)); a dashboard profile with the same name overrides the one here, and `config.yaml` stays the fallback.

The `limits` block controls input/output token budgets, image count and attachment size, speaker count, nearby-message count and time window, and ambient cooldown. Use [config-example.yaml](https://github.com/yor42/llmcord/blob/main/config-example.yaml) for the exact keys and defaults. `max_speakers` cannot exceed three.

Memory limits (all optional, positive whole numbers):

| Key | Meaning |
| --- | --- |
| `limits.memory_input_tokens` | Estimated tokens of transcript sent to one scene-summary or memory-extraction call; default `6000`. Long unsummarized stretches are summarized from their most recent messages that fit. |
| `limits.memory_output_tokens` | Maximum output tokens for a scene-summary call; default `550`. |
| `limits.summary_every_messages` | Summarize only once at least this many messages follow the last saved summary on the branch; `1`–`100`, default `1` (every turn). |
| `limits.extraction_every_turns` | Run memory extraction only on every Nth user turn of the branch; `1`–`100`, default `1` (every turn). |

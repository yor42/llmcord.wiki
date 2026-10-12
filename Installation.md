This guide runs the Discord bot locally. The dashboard also needs Discord OAuth and an HTTPS URL; see [Raspberry Pi deployment](Docker-on-Raspberry-Pi) for that setup.

## Requirements

- Python 3.12.
- A Discord application and bot token.
- A model reachable through OpenAI, Anthropic, or an OpenAI-compatible endpoint. The selected model profiles must support the calls used for dialogue, director decisions, and memory extraction.
- A Discord server where you can invite the bot and manage its channels.

In the Discord developer portal, enable **Message Content Intent** for the bot. Invite it with access to the intended channels and threads, including **View Channel**, **Read Message History**, **Send Messages**, **Use Application Commands**, and **Manage Webhooks**. Character lines are posted through per-character webhooks. For I Doubt It tables, also grant **Create Public Threads** and **Send Messages in Threads** in game channels.

## Install and configure

From the repository root:

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cp config-example.yaml config.yaml
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1` and copy the file with `Copy-Item config-example.yaml config.yaml`.

Edit `config.yaml`:

1. Set `models.dialogue`, `models.director`, and `models.memory` to profile names under `models.profiles`. They may all use one profile.
2. Replace the selected profile's placeholder `model` name with a model available to your account or endpoint.
3. Set `discord.development_guild_id` to your server ID while testing. The bot then syncs commands to that server during startup.
4. Keep `database_path` at `data/llmcord.sqlite3` unless you have a reason to move it.

Set credentials as environment variables; do not put them in `config.yaml` or commit them. For example, in PowerShell:

```powershell
$env:DISCORD_BOT_TOKEN = "your-bot-token"
$env:OPENAI_API_KEY = "your-api-key"
python llmcord.py
```

For Anthropic, select an `anthropic` profile and set its `api_key_env` variable. For Ollama or another OpenAI-compatible server, select a `compatible` profile and set `base_url` to the endpoint's OpenAI-style `/v1` URL. A compatible endpoint does not require a cloud API key in the current config loader. Image attachments require `supports_images: true` on the dialogue profile and actual image support from that model.

Run the bot with `python llmcord.py`. It creates the SQLite database if needed. To use the dashboard locally as well, it still requires a valid HTTPS `WEB_BASE_URL` for secure OAuth cookies; the [Pi guide](Docker-on-Raspberry-Pi) shows the intended Tailscale setup.

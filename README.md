# Discord.js TypeScript Bot Template

[Lire la documentation en français](README.fr.md)

A Discord.js v14 starter with strict TypeScript and automatic slash command discovery. It includes `/ping` to test your setup and `/clear` as a moderation example.

## Run your first command

1. Install **Node.js 24 LTS (24.17 or later)**. If you use nvm, run `nvm install` and `nvm use` from the repository directory.
2. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications). Copy the **Application ID** from **General Information** and the token from **Bot**. Under **Installation**, configure **Guild Install** with the `bot` and `applications.commands` scopes, then use the install link to add the bot to a server you can manage.
3. Clone the repository and install dependencies.

   ```sh
   git clone https://github.com/Pt74bsx/discordjs-typescript-bot-template.git
   cd discordjs-typescript-bot-template
   npm ci
   cp .env.example .env
   ```

   On PowerShell, use `Copy-Item .env.example .env` for the last line.
4. Fill in `.env` with your bot token, application ID, and test server ID. To copy the server ID, enable **Developer Mode** in Discord, then right-click the server icon.

   ```dotenv
   DISCORD_TOKEN=your_bot_token
   CLIENT_ID=your_application_id
   GUILD_ID=your_test_server_id
   ```

   Keep the token private. With `GUILD_ID` set, commands are registered in your test server.
5. Register the slash commands and start the bot.

   ```sh
   npm run deploy
   npm run dev
   ```

   Once the bot is online, run **`/ping`** in your test server. It should reply with timing and gateway latency.

## Add a command

Put a TypeScript file with a default command export under `src/commands/`. The loader discovers it automatically. Run `npm run deploy` again when the command name, description, or options change. See [the command example](docs/COMMANDS.md).

Run `npm run verify` to lint, type-check, test, and build. GitHub Actions runs the same checks. Use `npm start` to run the compiled bot after building.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Command categories](docs/COMMAND-CATEGORIES.md)
- [Production and health checks](docs/PRODUCTION.md)
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md)

Maintained by [Pt74bsx (Romain-Augusto)](https://github.com/Pt74bsx). [MIT license](LICENSE).

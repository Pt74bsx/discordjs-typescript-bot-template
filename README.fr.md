# Template de bot Discord.js en TypeScript

[Read the documentation in English](README.md)

Une base Discord.js v14 en TypeScript strict avec découverte automatique des commandes slash. La commande `/ping` permet de vérifier le démarrage. La commande `/clear` sert d’exemple de modération.

## Lancer ta première commande

1. Installe **Node.js 24 LTS (24.17 ou plus récent)**. Si tu utilises nvm, lance `nvm install` puis `nvm use` depuis le dossier du dépôt.
2. Crée une application dans le [portail développeur Discord](https://discord.com/developers/applications). Copie l’**Application ID** depuis **General Information** et le jeton depuis **Bot**. Dans **Installation**, configure **Guild Install** avec les scopes `bot` et `applications.commands`, puis utilise le lien d’installation pour ajouter le bot à un serveur que tu peux gérer.
3. Clone le dépôt et installe les dépendances.

   ```sh
   git clone https://github.com/Pt74bsx/discordjs-typescript-bot-template.git
   cd discordjs-typescript-bot-template
   npm ci
   cp .env.example .env
   ```

   Sur PowerShell, remplace la dernière ligne par `Copy-Item .env.example .env`.
4. Renseigne le jeton du bot, l’identifiant de l’application et celui du serveur de test dans `.env`. Pour copier l’identifiant du serveur, active le **mode développeur** dans Discord, puis fais un clic droit sur l’icône du serveur.

   ```dotenv
   DISCORD_TOKEN=ton_jeton
   CLIENT_ID=id_de_ton_application
   GUILD_ID=id_de_ton_serveur_de_test
   ```

   Garde le jeton privé. Avec `GUILD_ID`, les commandes sont enregistrées dans ton serveur de test.
5. Enregistre les commandes slash et démarre le bot.

   ```sh
   npm run deploy
   npm run dev
   ```

   Une fois le bot en ligne, lance **`/ping`** dans ton serveur de test. Le bot doit répondre avec les temps de traitement et de latence.

## Ajouter une commande

Crée un fichier TypeScript avec un export par défaut dans `src/commands/`. Le chargeur le découvre automatiquement. Relance `npm run deploy` si tu changes le nom, la description ou les options de la commande. Consulte [l’exemple de commande](docs/COMMANDS.md).

Lance `npm run verify` pour vérifier le lint, les types, les tests et la compilation. GitHub Actions exécute les mêmes contrôles. Après compilation, `npm start` lance la version compilée du bot.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Catégories de commandes](docs/COMMAND-CATEGORIES.md)
- [Production et endpoints de santé](docs/PRODUCTION.md)
- [Contribuer](CONTRIBUTING.md) et [sécurité](SECURITY.md)

Maintenu par [Pt74bsx (Romain-Augusto)](https://github.com/Pt74bsx). [Licence MIT](LICENSE).

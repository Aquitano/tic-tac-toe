# TicTacToe

TicTacToe is a browser-based game with authenticated multiplayer matches, persisted move history, and three AI levels.

[![License: GPL v3](https://img.shields.io/badge/License-GPL_v3-blue.svg)](https://github.com/Aquitano/tic-tac-toe/blob/main/LICENSE)

![TicTacToe main page](docs/main-page.jpeg)

## Features

- Sign in with Discord, GitHub, or Google through NextAuth.js. Authentication gives each match identifiable players and protects game actions.
- Create a two-player match, join one by game ID, or browse open matches that are waiting for a second player.
- Store the game state and every move in the database, so the move history can be loaded again while viewing a match.
- Play against three AI levels. Level 1 chooses an open position at random. Level 2 takes an available winning move when one exists. Level 3 also blocks immediate threats and uses minimax for the remaining move selection.

## Stack

- Next.js with React for the application and pages
- NextAuth.js for OAuth sign-in and sessions
- Prisma with SQLite as the default database
- tRPC for typed client-to-server procedures
- Tailwind CSS for the UI

## Local development

### Prerequisites

- Node.js 22.x
- pnpm

### Setup

1. Clone the repository and change into its directory.

   ```sh
   git clone https://github.com/Aquitano/tic-tac-toe.git
   cd tic-tac-toe
   ```

2. Install dependencies. The post-install script also generates the Prisma client.

   ```sh
   pnpm install
   ```

3. Copy `.env.example` to `.env`. Keep the default SQLite URL or set another `DATABASE_URL`, set `NEXTAUTH_URL`, and add credentials for Discord, GitHub, and Google. The application validates all six OAuth provider variables at startup, so each one must be non-empty even if you only use one provider. `NEXTAUTH_SECRET` is optional in local development and required in production.

4. Create or update the local database from the Prisma schema.

   ```sh
   pnpm exec prisma db push
   ```

5. Start the development server.

   ```sh
   pnpm dev
   ```

## Documentation

- [Folder structure](docs/Structure.md)
- [tRPC procedures and routes](docs/Procedures.md)
- [Move sequence diagram](docs/SequenceDiagram.md)
- [Technologies](docs/Technologies.md)

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

# Technologies

This page explains the role of the main technologies in the TicTacToe application.

## Next.js

Next.js provides the application runtime, page routing, and API route integration. The project uses the Pages Router, with React components for the game screens and Next.js API routes for the tRPC handler.

## NextAuth.js

NextAuth.js handles OAuth sign-in with Discord, GitHub, and Google. It creates the user session used by protected game procedures, so multiplayer games can identify their players and enforce turn ownership.

## Prisma

Prisma provides the type-safe database client and schema. SQLite is the default database for local development. The schema stores users, authentication records, multiplayer and AI games, and the moves belonging to each game. `prisma db push` creates or updates this schema during setup.

## tRPC

tRPC exposes the typed procedures used by the client and server. The game router covers creating and joining games, listing open games, making moves, and loading game data without a separate handwritten API schema.

## Tailwind CSS

Tailwind CSS supplies the utility classes used by the React components for layout, colors, spacing, and responsive states.

## How the stack fits together

Next.js renders the pages and hosts the tRPC endpoint. NextAuth.js supplies the authenticated session, tRPC handles typed game operations, and Prisma persists the resulting users, games, and moves. Tailwind CSS styles the pages and game controls.

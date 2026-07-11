# Family Travel Tracker

A small Express and EJS app for tracking which countries each family member has visited. The app stores data in PostgreSQL and lets you add family members, switch between them, and record new visited countries on the map.

## Features

- Add family members with a name and color.
- Switch between members to view each person's travel history.
- Search for a country and add it to the selected member's visited list.
- Render a world map with visited countries highlighted.

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a PostgreSQL database and run the schema in `queries.sql`.

3. Set these environment variables if needed:

   - `PORT`
   - `DB_USER`
   - `DB_HOST`
   - `DB_NAME`
   - `DB_PASSWORD`
   - `DB_PORT`

4. Start the app:

   ```bash
   node index.js
   ```

5. Open `http://localhost:3000` in your browser.

## Database

The app expects these tables:

- `users`
- `visited_countries`
- `countries`

The sample setup in `queries.sql` creates `users` and `visited_countries` and seeds a few rows.

## Notes

- The app uses `dotenv` for configuration.
- PostgreSQL must be running before the server starts.
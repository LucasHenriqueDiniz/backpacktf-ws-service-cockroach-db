# backpack.tf listings in CockroachDB

Listens to the public [backpack.tf](https://backpack.tf) websocket, where every change to a Team Fortress 2 listing is announced, to keep a copy of the listings in a CockroachDB database. The idea was to feed a program that sets prices.

**It is archived and unfinished**, a study from August 2024. As it stands it does not start, and it does not save the listings:

- `src/datasource.ts` imports `"./PrismaClient "`, with a space at the end. Without the space, it compiles.
- `handleWebSocketMessage`, in `src/websocket.ts`, looks at the list of listings to save before the loop that fills it has finished, so the list is empty. A `for...of` with `await` in place of the `forEach` waits for it.

It is not affiliated with backpack.tf.

## Running it

After the two fixes above, with Node 22 or newer, which has the websocket client built in, and a CockroachDB database:

```bash
npm install
cp example.env .env      # then put the address of your database in DATABASE_URL
npx prisma db push       # creates the tables
npm start
```

## How it was made

- **`src/websocket.ts`**: connects, connects again when the line drops, waiting longer each time, and reads each event.
- **`src/datasource.ts`**: writes and deletes in the database, through Prisma. Old listings go away each time it connects.
- **`prisma/schema.prisma`**: the two tables, items and listings.
- **`src/exampleEventWS.json`**: an example of what the websocket sends.

## License

[MIT](LICENSE)

# Tasks (Notion + Cloudflare Worker)

Repo layout (top level): `public/` (the app), `worker.js` (serves the app and talks to Notion at /api), `wrangler.jsonc`, `README.md`.

## Cloudflare
1. Keep the Git-connected Worker named `todo` (the name in `wrangler.jsonc` must match). Settings > Builds: build command empty, deploy command `npx wrangler deploy`.
2. Push to GitHub and wait until the deployment is done.
3. Settings > Variables and Secrets > Add, type **Secret**, for each of: `NOTION_TOKEN`, `NOTION_DB`, `APP_PASSWORD`. Optional: `TZ_NAME` (default Europe/Vienna).
4. Test: open `https://YOUR-WORKER.workers.dev/api?key=YOUR_PASSWORD`. It should show a list of your tasks.
5. Only for a brand-new Notion database: `/api?setup=1&key=YOUR_PASSWORD` once. It adds the columns.

## iPhone
Open the address in Safari > Share > Add to Home Screen.

## How it works
- Repeating tasks are template rows (Repeat is not "none"). The app creates a normal row per day/week/month. They are listed under "Repeating".
- Sorting: importance x 2, plus up to 10 points as the deadline gets closer. A day ends at 03:00.
- Chart: a task counts on its deadline day, weighted by importance. Tap a past day to see it.

## Board and Dashboard
- The Board needs one extra Notion column ("Status"). After deploying, open `/api?setup=1&key=YOUR_PASSWORD` once more to add it.
- Habits are repeating tasks that repeat daily. They sit in their own "Habits" section in the list.
- Counters: write the count and goal in the title, for example "Send emails 4/10". The numbers become a counter with +1. This needs two more Notion columns ("Goal", "Count"): open `/api?setup=1&key=YOUR_PASSWORD` once more after deploying.

## Work view
A checklist for the hotel shift. The ticks live only on the device you use (localStorage) and uncheck themselves every day at 03:00. Below it is a note that saves by itself to Notion (a row named "__note:work") and stays until you delete the text.

## Notes view
A list with sub-lists, saved as indented text in Notion (a row named "__note:list"). Tap a line to edit it, + adds a sub item, the cross removes it. No database changes or setup link are needed for the notes.

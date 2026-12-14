# MyZina Distribution

A single-page app (`index.html`) for stores, zones, drivers, routes and deliveries.

## Put it on GitHub (free link)

1. On github.com, create a new **public** repository, for example `myzina-distribution`.
2. Choose **uploading an existing file**, drop in `index.html` and `README.md`, then **Commit changes**.
3. Open **Settings → Pages**. Under *Branch*, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two your link is `https://YOUR-USERNAME.github.io/myzina-distribution/`.

The code is public, but your stores are not: they stay in your browser. Never upload a backup file or your API key to the repository.

## Switch on Google Maps

The app uses the free OpenStreetMap until a key is added.

1. In Google Cloud Console, create a project and turn on billing.
2. Enable **Maps JavaScript API** and **Places API (New)**.
3. Create an API key. Restrict it to your website `https://YOUR-USERNAME.github.io/*` and to those two APIs.
4. Under **Quotas**, set daily limits (for example 300 map loads and 100 text searches). This is the real protection against charges; the limit inside the app only covers this browser.
5. In the app: **Data** tab, paste the key, **Save and reload**.

## Daily use

- Add your box types first, then drivers, stores and zones.
- Always open the app from the same link in the same browser: that is where the data is saved.
- Press **Download backup** every day. Clearing browser data erases everything; **Restore from file** brings it back.

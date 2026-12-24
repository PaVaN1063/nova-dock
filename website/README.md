# Nova Dock website

The website for [Nova Dock](https://github.com/PaVaN1063/nova-dock): a floating dock that takes the place of the Windows taskbar.

It's a plain HTML page with no build step. The dock at the bottom of the page is a working demo.

## Run it

```
npx serve .
```

## Release a new app version

1. Upload the new installer to this repo.
2. In `vercel.json`, change the `/download` destination to the new file.
3. In `index.html`, update the version number, file name, size, SHA-256 and "New in version" list.

Push to `main` and Vercel puts it live (its Root Directory is `website`).

---

Designed by Pavan Kumar Naraharisetti. Sponsored by PCWALKERS.

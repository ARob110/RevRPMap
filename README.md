# Lore Map: United States (live edition)

An interactive map for worldbuilding. Paint states and counties by faction or status, draw custom zones, and drop pins. Every state, county, zone and pin can hold its own lore.

Anyone with the link can view the map without an account. Editors sign in with an emailed link, and their changes show up live for everyone who has the map open. Data is stored in Supabase.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app. The Supabase project URL and publishable key are near the top. |
| `us.json` | US state and county shapes (from [us-atlas](https://github.com/topojson/us-atlas), US Census Bureau data) |
| `lib/` | d3, topojson-client and supabase-js, bundled so nothing loads from other sites |

## Put it on GitHub Pages

1. Create a repository on GitHub and upload everything in this folder to its root, keeping the `lib/` folder.
2. In the repository, go to **Settings → Pages**. Set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
3. After a minute or so, the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Connect sign-in to your site (do this once)

In Supabase, go to **Authentication → URL Configuration**:

- **Site URL**: your GitHub Pages address, for example `https://yourname.github.io/lore-map/`
- **Redirect URLs**: add the same address. If you also test locally, add `http://localhost:8000/` too.

Without this, the sign-in email sends editors to the wrong place.

## Editors

Only emails on the `editors` list can change the map. Everyone else gets a read-only view. To add an editor, run this in Supabase's **SQL Editor**:

```sql
insert into public.editors (email) values ('friend@example.com');
```

To remove one:

```sql
delete from public.editors where email = 'friend@example.com';
```

## Backups

**Export / import → Download backup** saves the whole map as a JSON file. Editors can paste a backup into the same box and press **Import** to restore it. That replaces the map for everyone.

## Security notes

- The **publishable key** in `index.html` is meant to be public. The database's row-level security rules are what limit editing to the editors list.
- Never put a **secret** or **service_role** key in this site.

## Run it locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Controls

| Key | Tool |
| --- | --- |
| V | Select: click anything to read or edit its lore; drag to pan |
| B | Paint: click or drag across states or counties |
| Z | Zone: click corners, then Enter or double-click to close |
| P | Pin |
| E | Erase |
| Right-drag or Space + drag | Pan with any tool (plain drag also pans with Select, Pin and Zone) |
| Ctrl/Cmd + Z | Undo |

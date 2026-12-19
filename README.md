# KittyCollect download site

1. Export your game from Godot (Windows Desktop and Android presets).
2. Put the files in `downloads/` with these exact names:
   - `downloads/KittyCollect.exe`
   - `downloads/KittyCollect.apk`
3. Push everything in this folder to a GitHub repo.
4. In the repo: Settings > Pages > Deploy from a branch > `main` / `(root)`.
5. Your site will be at `https://<username>.github.io/<repo>/`.

Files over 100 MB can't be pushed to a normal repo. If yours is that big, upload
them to a GitHub Release instead and change the two `href`s in `index.html`.

Do NOT commit `KittyCollect.keystore` from your Godot project. It signs your Android app.

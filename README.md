# Clips site

A static portfolio for your clips. No build step, no database.
Every video or GIF in the `clips/` folder shows up on the site automatically.

## Set up (once)

1. Create a **public** repository on GitHub. Naming it `YOURNAME.github.io` gives you the cleanest URL.
2. Upload `index.html` and the `clips` folder to the repository (**Add file → Upload files**).
3. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://YOURNAME.github.io` (or `https://YOURNAME.github.io/REPO`).

## Add a clip (every time)

Open the `clips` folder on GitHub, then **Add file → Upload files**, drag your clips in, and **Commit changes**.
The site updates about a minute later. Nothing else to edit.

## Tips

- **Categories:** put clips in subfolders (`clips/Gameplay/ace.mp4`). Filter buttons appear on their own.
- **Order:** newest first by file name, so start names with a date: `2026-11-30-ace.mp4`.
- **Titles:** taken from the file name (`2026-11-30-ace.mp4` becomes "2026 11 30 ace"). To set your own, create `clips.json` next to `index.html`:

  ```json
  {
    "Gameplay/2026-11-30-ace.mp4": { "title": "Ace on Ascent" },
    "funny-fail.mp4": { "title": "Fail of the week", "category": "Funny" }
  }
  ```

- **File size:** the GitHub website accepts files up to 25 MB; git accepts up to 100 MB. Compress long clips to H.264 `.mp4` (HandBrake works well). `.mov` often won't play in Chrome.
- **Look:** dark, glassy, Apple TV style. Hover a clip to scrub through it; the page glows with a soft colour taken from the clip.
- **Custom domain, or testing on your PC:** set `repo: "username/repo"` in the `SITE` block at the top of the script in `index.html`. To preview locally without GitHub, list your files in `clips.json` and run `python -m http.server`.

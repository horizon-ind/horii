# horii

A small, personal gallery for videos and images, hosted on GitHub Pages.
Drop files into the `clips` folder and they show up on the site by themselves. Links you paste into Discord turn into a clean card that plays the clip.

## What's in the repo

```
your-repo/
├── .github/
│   └── workflows/
│       └── pages.yml     builds the site and the Discord cards
├── clips/                your videos and images (subfolders are fine)
├── index.html            the website
├── clips.json            optional: custom titles and categories
└── README.md
```

## Set up (once)

1. Create a **public** repository on GitHub. Naming it `YOURNAME.github.io` gives the cleanest address.
2. Upload `index.html`, the `clips` folder, and the workflow file at `.github/workflows/pages.yml`.
   On GitHub use **Add file → Create new file** and type `.github/workflows/pages.yml` as the name, then paste the contents.
3. Open **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Open the **Actions** tab and wait for **Publish site** to get a green tick. If it hasn't started, run it with **Run workflow**.
5. Your site is live at `https://YOURNAME.github.io` (or `https://YOURNAME.github.io/REPO`).

## Add a clip (every time)

Open the `clips` folder on GitHub, choose **Add file → Upload files**, drag your clips in and **Commit changes**.
The workflow runs on every commit, so the site and its Discord cards update after a minute or two. There's nothing else to edit.

## Sharing on Discord

Open a clip on the site and click the link icon at the top of the viewer. The copied link looks like `.../v/my-clip.mp4.html`.
Pasted into Discord it becomes a card with the clip's name at the top, the picture or video in the middle, and your name at the bottom. Videos play when you press play. Anyone who clicks the link is taken to that clip on your site.

- Supported files: `.mp4`, `.webm`, `.mov`, `.gif`, `.webp`, `.png`, `.jpg`, `.jpeg`, `.avif`. Other types (such as `.m4v`) copy a plain link to the file.
- Discord remembers previews for about 30 minutes. After replacing a file, add `?v=2` to the end of the link to see the new one straight away.
- Very long clip names can make a card too big for Discord, and the workflow prints a warning. Shorten the name.
- To change the name at the bottom of the card or the colour of its stripe, edit `NAME` and `ACCENT` near the top of `pages.yml`.

## The site

- **Filters:** category buttons (one for each top-level folder in `clips`), search, a file type filter (shown when you have more than one type) and sorting by name or type.
- **Viewer:** click a clip to open it. Arrow keys or the on-screen arrows move between clips.
- **Video player:** custom controls with hover scrubbing on the thumbnails. Keys: `Space` or `K` play and pause, `J` and `L` skip 5 seconds, `M` mute, `F` fullscreen, `↑` and `↓` volume.
- **Image viewer:** click or tap to zoom, drag to move around, use the mouse wheel or pinch, or press `+`, `-` and `0`.
- **Spoilers:** name a file `spoiler_something.mp4` (or set `"spoiler": true` in `clips.json`) and it stays blurred until you click it. The name shown on the site and in Discord leaves out the `spoiler_` part.
- **Feel:** smooth Lenis-style scrolling, a soft blur along the top edge when scrolled, a thin scrollbar that hides when idle, and a glow that takes its colour from the clip under your cursor.

## Tips

- **Categories:** put clips in subfolders, for example `clips/Gameplay/ace.mp4`.
- **Order:** the default sort is name Z to A, so starting names with a date (`2026-11-30-ace.mp4`) puts the newest first.
- **Titles:** taken from the file name, so `2026-11-30-ace.mp4` becomes "2026 11 30 ace". To set your own, create `clips.json` next to `index.html`:

  ```json
  {
    "Gameplay/2026-11-30-ace.mp4": { "title": "Ace on Ascent" },
    "funny-fail.mp4": { "title": "Fail of the week", "category": "Funny", "spoiler": true }
  }
  ```

- **File size:** the GitHub website accepts files up to 25 MB, and git up to 100 MB. Compress long clips to H.264 `.mp4` with AAC audio (HandBrake works well). `.mov` often won't play in Chrome.
- **Custom domain, or testing on your PC:** set `repo: "username/repo"` in the `SITE` block at the top of the script in `index.html`. To preview locally, run `python -m http.server` and drag files onto the page. The copy link button is hidden in local previews.
- **Right-click and dragging** are switched off on the page to discourage casual saving. Anyone with a direct file link can still download the file.

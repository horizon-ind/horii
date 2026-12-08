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
├── clips.json            optional: custom titles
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

## Using the site

### Finding clips

- **Folder explorer:** if `clips` has subfolders, a folders button appears at the left of the top bar (on phones it's the round button in the bottom right corner). It opens a tree of your folders with the number of clips in each.
  - Click a folder to show its clips (subfolders included). **All Files** shows everything.
  - Click the arrow next to a folder to open or close its subfolders. Libraries with 12 folders or fewer start fully open.
  - Keyboard: `↑` `↓` move, `→` opens a folder, `←` closes it, `Home` and `End` jump to the first and last.
  - The explorer starts closed. On wide screens (1900px and up) it opens in the empty space to the left of the gallery and stays there until you press the button again. On smaller screens it floats over the page and closes when you click elsewhere or press `Esc`. On phones it's a drawer: swipe it left, tap the dark area, or tap the button again to close it.
  - A number prefix on a folder name is used for ordering only and is hidden, so `01-Gameplay` shows as "Gameplay".
- **Breadcrumb:** the path of the folder you're in is shown above the gallery (click any part to jump back to it), along with the number of items.
- **Search:** type in the search box to filter by title or file path. Search works inside the folder you're currently viewing.
- **File type filter:** appears when you have more than one file type (for example `.mp4` and `.gif`).
- **Sort:** Name A–Z (default), Name Z–A, or Type.

### Watching and viewing

- **Opening a clip:** click a thumbnail. Arrow keys, the on-screen arrows, or swiping left and right on a phone (images) move to the previous or next clip. `Esc` or the close button closes it.
- **Hover preview:** on desktop, move your mouse across a video thumbnail to scrub through it.
- **Video player:** custom controls with a seek bar, volume and fullscreen. Keys: `Space` or `K` play and pause, `J` and `L` skip 5 seconds, `M` mute, `F` fullscreen, `↑` and `↓` volume.
- **Image viewer:** click or tap to zoom, drag to move around, use the mouse wheel or pinch, or press `+`, `-` and `0` (reset). The zoom buttons are in the pill at the bottom of the viewer.
- **Copy link:** the link icon at the top of the viewer copies a shareable link for the open clip (see "Sharing on Discord" below). The icon turns into a tick and a "Copied to clipboard" message appears.
- **Feel:** smooth Lenis-style scrolling, a soft blur along the top edge when scrolled, a thin scrollbar, a soft light that follows your mouse, and a glow behind the page that takes its colour from the image under your cursor.

### Naming tricks (file name prefixes)

Put these at the very start of a file name. They can be combined in any order (`s_f_name.mp4` and `f_s_name.mp4` both work) and they are **never shown** in the title on the site or in Discord.

| Prefix | What it does |
| --- | --- |
| `s_` | **Spoiler.** The thumbnail is blurred and marked "Spoiler". The first click reveals it, the second click opens it. If you open it straight away it's covered until you click "Click to reveal". |
| `f_` | **Folder only.** The clip only appears inside its own folder, not under **All Files** or the top level. Only works for clips inside a subfolder. |

Examples:

- `clips/Gameplay/s_clutch-ending.mp4` is a spoiler inside the Gameplay folder, shown as "clutch ending".
- `clips/Gameplay/f_s_boss-fight.mp4` is a spoiler that only shows up when you open the Gameplay folder.

The old `spoiler_` prefix is no longer used. Rename those files to start with `s_` instead.

Spoilers are blurred on the site only. In Discord the card shows the clip normally, so don't share a spoiler link where you don't want it seen.

Clips tagged `f_` also won't show up in search results until you open their folder.

## Sharing on Discord

Open a clip on the site and click the link icon at the top of the viewer. The copied link looks like `.../v/my-clip.mp4.html`.
Pasted into Discord it becomes a card with the clip's name at the top, the picture or video in the middle, and your name at the bottom. Videos play when you press play. Anyone who clicks the link, or the **Open** button on the card, is taken to that clip on your site, even if it's a folder-only (`f_`) clip.

- Supported files: `.mp4`, `.webm`, `.mov`, `.gif`, `.webp`, `.png`, `.jpg`, `.jpeg`, `.avif`. Other types (such as `.m4v`) copy a plain link to the file.
- Discord remembers previews for about 30 minutes. After replacing a file, add `?v=2` to the end of the link to see the new one straight away.
- Very long clip names can make a card too big for Discord, and the workflow prints a warning. Shorten the name.
- To change the name at the bottom of the card or the colour of its stripe, edit `NAME` and `ACCENT` near the top of `pages.yml`.

## Tips

- **Folders:** put clips in subfolders, for example `clips/Gameplay/ace.mp4`. Nested folders work too (`clips/Gameplay/Valorant/ace.mp4`).
- **Order:** the default sort is name A to Z. To show the newest first, start names with a date (`2026-11-30-ace.mp4`) and choose **Name Z–A** in the sort menu.
- **Titles:** taken from the file name with the prefix tags removed, so `2026-11-30-ace.mp4` becomes "2026 11 30 ace". To set your own, create `clips.json` next to `index.html`:

  ```json
  {
    "Gameplay/2026-11-30-ace.mp4": { "title": "Ace on Ascent" },
    "funny-fail.mp4": { "title": "Fail of the week", "spoiler": true },
    "Gameplay/boss.mp4": { "folderOnly": true }
  }
  ```

  `"spoiler": true` and `"folderOnly": true` do the same as the `s_` and `f_` prefixes (for the website only; the Discord card uses the title). The key is the path inside `clips`.
- **File size:** the GitHub website accepts files up to 25 MB, and git up to 100 MB. Compress long clips to H.264 `.mp4` with AAC audio (HandBrake works well). `.mov` often won't play in Chrome.
- **Loading:** thumbnails load as you scroll, so a big library stays quick to open.
- **Custom domain:** set `repo: "username/repo"` in the `SITE` block at the top of the script in `index.html`.
- **Right-click and dragging** are switched off on the page to discourage casual saving. Anyone with a direct file link can still download the file.

## Testing on your PC

Open `index.html` in Chrome or Edge (double-click it, or run `python -m http.server` and visit `http://localhost:8000`). The page shows a **Select Clips Folder** button: pick your `clips` folder and the gallery loads from it, subfolders included, without uploading anything. The folder explorer, spoilers, `f_` tags and search all work as they will online.

- In other browsers, or if no folder picker is available, drag clips onto the page to preview them (no subfolders).
- The copy link button is hidden in local previews because there is no shareable address yet.
- Previews are read-only: nothing is changed or uploaded.

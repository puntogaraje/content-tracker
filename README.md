# Content Tracker

A light, cream-coloured social media content tracker for any brand and any month. Plan posts, preview how they will look on Facebook (static graphic, carousel or reel), and export a client-ready PDF.

No build step, no dependencies, no server: the whole app is a single `index.html`.

## Workflow
1. **Import** — drag your Excel content calendar anywhere onto the page (or click *⬆ Import Excel*). The tracker reads it, shows a review list, and fills in captions, formats, pillars, carousel pages, reel scenes, CTAs and asset lists. Click **Save to tracker**.
2. **Revise** — click any post to edit anything. Re-importing an updated sheet *updates* matching posts and keeps your photos and notes.
3. **Add media** — drag photos onto a post's preview (or the *Graphic copy* tab), then click **💾 Save**. Add an optional revision note; the post shows "Rev 1, Rev 2…" so you can track changes.
4. **Share** — use the **Preview** tab for a screenshot-friendly feed of the month, or **Export PDF** for a paginated client document.

Excel columns are matched by header name (Date, Posting Time, Content Pillar, Topic, Hook / Headline, Format, Content Goal, Key Message, Caption Copywriting, CTA, Hashtags, Language, Asset / Footage Needed, Status, Approval, Published Link, Notes, Graphic Headline / Subhead / Body Copy / On-Graphic CTA Page). A sample file is in `examples/`. Rows with no date (e.g. "For November") go to the idea bin of that month.

> Reading Excel files uses [SheetJS](https://sheetjs.com/) loaded from cdnjs, so the first import needs an internet connection.

## Features
- **Any month** — browse with ‹ › and plan as far ahead as you like; each month has its own theme line.
- **Calendar, Board and List views** — drag posts between dates, or between status columns on the Board.
- **Post previews** — Facebook-style mock-up with caption and "See more", swipeable carousels, and reels in a phone frame with timed scenes and a play button.
- **Drag-and-drop photos** — drop images on the preview or the Graphic copy tab; carousels and reels add pages/scenes automatically.
- **Idea bin** — park unscheduled ideas for the month, then drag them onto a date.
- **Brand-neutral** — set your brand name, handle, logo, colours, default CTA line and content pillars in ⚙ Settings.
- **Client PDF** — *Export PDF* builds a cover, calendar overview and one page per post. Choose what to show (status, assets, internal notes), then use *Print / Save as PDF*.
- **Backup & restore** — download/import everything (including photos) as JSON.

## Use it
Open `index.html` in a browser, or host it for free with GitHub Pages.

### Deploy with GitHub Pages
1. Create a repository and push these files to the `main` branch.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. The included workflow (`.github/workflows/pages.yml`) publishes the site on every push. Your URL will be `https://<user>.github.io/<repo>/`.

(Alternatively choose **Deploy from a branch → main / root**; `.nojekyll` is included.)

## Your data
Everything is saved in your browser's `localStorage` (photos are resized to ~1000 px). Nothing is uploaded anywhere. Use **Settings → Download backup** to move data between devices or browsers.

## Saving the PDF
The PDF uses your browser's print dialog, so it works offline. In the dialog choose **Save as PDF**, paper size **A4**, and turn **Background graphics** on so photos and colours print.

## License
MIT

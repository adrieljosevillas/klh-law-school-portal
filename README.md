# KLH Law School Portal

A case library for law students taking Administrative Law and Law on Public Officers. It puts the 192 cases in the course syllabus in one place, so students can find an assigned case and read it without searching the web.

**[Open the portal](https://klh-law-school-portal.vercel.app)**

## What it does

- **Search** by case title, citation or syllabus topic.
- **Browse** 20 topics in two parts, in the same order as the syllabus.
- **Bookmark** cases and mark them as read. Progress is saved in the browser, so there's no account.
- **Check the source.** Each case page keeps a link to the decision it came from.
- **Light and dark themes**, with a layout that works on phones.

## How it's built

Python scripts turn the syllabus into structured data, match each case to its source and generate one static page per case. The browser side is plain HTML, CSS and JavaScript, with no framework.

| Path | What's there |
| :-- | :-- |
| `content/` | Syllabus data and the source verification report |
| `scripts/` | Syllabus parsing, case matching and the page builder |
| `dist/` | The finished site that gets deployed |

## Run it locally

The built site is already in `dist/`, so any static server works:

```sh
python -m http.server 8000 --directory dist
```

Then open <http://localhost:8000>.

Rebuilding the pages also needs `lxml` and a local cache of the source decisions, which isn't in this repository.

## Credits

Designed and developed by [Adriel Jose Villas](https://adrielvillas.vercel.app) for KLH Law Firm.

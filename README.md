# AI and Buddhist Studies in Kyoto

A bilingual site for **AI and Research in Buddhist Studies & beyond** (March 5, 2027) and the associated **Symposium on Research Methods and AI in Buddhist Studies** (March 6, 2027).

## Preview locally

Install Ruby and Bundler, then run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve --source docs --baseurl /aikyoto
```

Open http://localhost:4000/aikyoto/. The routes below are relative to that address.

| Page | English | Japanese |
| --- | --- | --- |
| Overview | `/` | `/ja/` |
| Workshop | `/workshop/` | `/ja/workshop/` |
| Symposium | `/symposium/` | `/ja/symposium/` |
| Instructors | `/instructors/` | `/ja/instructors/` |

## Edit event content

Update each page's introduction in its `index.md` and shared event information in `docs/_data/workshop.yml` or `docs/_data/symposium.yml`. Have the organizers review the Japanese titles and both language versions before publishing. The symposium venue and participation arrangements can be added independently of the workshop's.

- Add a top-level `program` list in chronological order. Each entry takes quoted `start` and optional `end` times in 24-hour JST, `en.title` and `ja.title`, and an optional `speakers` list of speaker IDs.
- Add a top-level `speakers` mapping keyed by lowercase, hyphenated IDs. Each speaker takes `en` and `ja` entries with `name`, plus optional `affiliation`, `talk`, and Markdown `abstract`.
- Add confirmed logistics under an event's `en` and `ja` entries. Use `venue`, `venue_url`, and optional Markdown `directions` for the venue. Use Markdown `attendance` and an optional `registration_url` for participation instructions.

Section links appear when the corresponding content is present. Check the equivalent page in both languages after editing.

For a longer section, put a short teaser below its heading and wrap the remaining Markdown in a disclosure. Use a descriptive label in the page's language.

```markdown
## Background

A short summary that stays visible.

<details class="read-more" markdown="1">
<summary>Read more about the background</summary>

The rest of the section can use **Markdown**.

</details>
```

## Add instructor profiles

Replace the empty list in `docs/_data/instructors.yml` using the commented example. Add one record per person in the desired display order, with a unique lowercase ID, an approved portrait, and a short bio in English and Japanese. Store photos under `docs/assets/images/instructors/` and use a site-relative path such as `/assets/images/instructors/given-family.webp`. The layout crops portraits to a square, so use a centered headshot.

## Publish on GitHub Pages

After editorial approval, push `main` to the target repository. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/docs`, then save. Check the deployment and open all published routes, including the language links, venue link, and shared stylesheet.

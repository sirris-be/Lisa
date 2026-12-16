# LISA repository guide

## Site structure

- `docs/` is the Jekyll source for the LISA project site at `lisa-ai.be`. Pages use HTML, Liquid, and YAML front matter. The Dockerfile runs `jekyll serve --source docs`, and Node.js is used for development tooling.
- `docs/_layouts/page.html` wraps general pages. `docs/_layouts/event.html` renders the event metadata, calendar link, description, and recordings. Shared page elements are in `docs/_includes/`.
- `docs/_data/nav.yml`, `people.yml`, `advisory.yml`, and `resources.yml` feed the navigation, People, Advisory, and Resources pages. Local PDFs and images live under `docs/assets/doc/` and `docs/assets/img/`.
- Jekyll compiles `docs/assets/css/style.scss` to `style.css`. The browser module `docs/assets/script/script.mjs` marks the active navigation item and populates the Upcoming sidebar. It imports `docs/assets/script/events.json`, which is a Liquid template rendered by Jekyll from `site.events`.

## Add or update an event

1. For a new event, create `docs/_events/<next-number>-<short-slug>.html`. The filename determines the public path `/events/<number>-<short-slug>.html` and the calendar filename. Keep existing filenames stable.
2. Use `layout: event`, `date: YYYY-MM-DD`, `title`, `short_title`, and `duration` with `from` and `to` as quoted `"HH:MM"` strings in `Europe/Brussels` time. Put the description and speaker bios in the HTML body. See `docs/_events/6-knowledge-graph.html` for an example.
3. Add each video to the `recordings` list with `title` and `url`. For an MP4, use the direct video URL. For YouTube, use a watch URL and an `embed_url` for the iframe, as in `docs/_events/8-trustworthiness-knowledge.html`. The event layout provides both a link and an embedded player.
4. To feature a recording on Resources as well, add an entry to `docs/_data/resources.yml` with `link`, `title`, `author`, and `summary`. Use `LISA Online Webinar` for webinar recordings to match existing entries.
5. Generate and include the matching `docs/assets/ics/<number>-<short-slug>.ics` when adding an event or changing its calendar details. A recording-only update needs no calendar regeneration.

The Events page lists the entire collection in reverse date order. The sidebar lists upcoming events. Both pick up entries from `docs/_events/` automatically.

## Calendar generation

Run `node lib/gen-ics.mjs` (or `make gen-ics`) from the repo root after installing dependencies. The generator parses event front matter with `js-yaml` and validates it using `lib/validate.mjs`, which builds an Ajv schema from `lib/types.d.ts`. The generator rewrites calendar files with fresh `DTSTAMP` values. Include the calendar files for the events being changed and avoid unrelated timestamp churn.

The generator's front matter parser expects LF line endings. On Windows, Git may check out event files with CRLF or mixed line endings, causing `Missing frontmatter`. To validate or generate without changing existing files, use a temporary workspace with LF-normalized copies of `docs/_events/`, a copy of `lib/types.d.ts`, and an empty `docs/assets/ics/`. Run the original generator by absolute path with that temporary workspace as the working directory so it can resolve the repo's installed Node dependencies. Copy back only the relevant `.ics` output.

## Local checks

- Install the locked Node dependencies with `npm ci` (`npm.cmd ci` in PowerShell if execution policy blocks `npm.ps1`). `make setup` is the README's setup path and also configures `.githooks`.
- Use `make serve` with Docker running to regenerate calendars, build the image, and preview at `http://localhost:4000`. To preview using the checked-in calendars, run `docker build --platform linux/amd64 -t lisa-site .` and then `docker run --rm -p 4000:4000 -v "${PWD}:/srv/jekyll" lisa-site` from the repo root. Run through Jekyll to check Liquid and the generated sidebar data.
- For an event change, check the listing, event date and times, calendar download, and any recording link and player. Check the Resources page when its data changes.
- There is no npm test script. Use targeted Prettier checks and `git diff --check`. The pre-commit hook checks Markdown, JavaScript (`.js`), and TypeScript (`.ts`) formatting. The Liquid `events.json` template is excluded from Prettier.

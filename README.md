# CEMS Flood Gantt

A small, dependency-aware Gantt chart for release planning (e.g. GloFAS/EFAS releases). It is a static web app with no build step: plain HTML, CSS and JavaScript, rendered with [Frappe Gantt](https://frappe.io/gantt) from a CDN.

## How it works

- **`index.html`** is the page. It loads Frappe Gantt, then `settings.js`, then `app.js`.
- **`settings.js`** sets `window.GANTT_SETTINGS`: the `dataUrl` the tasks are loaded from, the default chart title, and optional layout values (row height, column widths, sidebar width).
- **`app.js`** has all the app logic. It loads the task data, draws the chart and the task sidebar, and handles editing (a task dialog, dragging, dependencies, zoom).
- **`style.css`** holds the styles.

### Where the data comes from

Tasks come from a JSON file such as the ones in [`data/`](data/). On start the app:

1. fetches `dataUrl` from `settings.js` if it is set (falling back to the copy cached in `localStorage` if the fetch fails), or
2. without a `dataUrl`, uses the cached copy, then `./data.json`, or
3. otherwise asks you to pick a file or start an empty chart.

The data can be a JSON array or newline-delimited JSON (one task per line). Each task looks like this:

```json
{"ID": 200, "Title": "Define aim and version number", "Description": "...",
 "Assignee": "Jane Doe", "group": "Planning", "progress": 0,
 "start": 1765497600000, "end": 1766102400000, "time": 7,
 "Blocked by": [100], "Blocking": [400], "milestone": false}
```

`start` and `end` are epoch milliseconds, and `time` is the duration in days. Edits made in the browser stay in `localStorage`. Use **Download JSON** in the settings drawer (⚙) to save them, and commit the file to `data/` to share them.

## Running locally

Serve the folder over HTTP, for example:

```sh
python3 -m http.server
```

Then open http://localhost:8000. If you open `index.html` directly from disk (`file://`), the browser blocks reading local files, so use **Load JSON** to pick a data file instead.

## Deploying

`deploy.sh` uploads the app files and `data/*.json` to the `release-planning` site with `sitesctl` (run `sitesctl auth login` first). Pass a single file path to upload only that file.

# CSBS Timetabling

A browser-based timetable planner that models course conflicts as a graph and assigns conflict-free time slots through graph coloring.

## Features

- Interactive conflict graph with node inspection, dragging, and editable conflict edges
- DSATUR, Welsh–Powell, and greedy coloring strategies with step-by-step playback
- CSBS course and lab presets, plus a weekly timetable reference
- Colored timetable, adjacency matrix, and weekly views
- Add or remove events and export the schedule as CSV

## Run locally

No build step or framework is required. From the repository root, start a static web server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/>. The root `index.html` redirects to the existing application file. Internet access is needed for the app's Google Fonts and Tailwind CSS CDN resources.

## Public site

<https://jaikishore2026-max.github.io/CSBS_Timetabling_forDM/>

The application is also available directly at [the app page](https://jaikishore2026-max.github.io/CSBS_Timetabling_forDM/conflict_free_timetabling_graph_coloring_engine_prototype.html).

## Deployment

`.github/workflows/static.yml` deploys the repository root to GitHub Pages when changes are pushed to `main`, and supports manual runs from the Actions tab. It uses the official Pages configure, artifact upload, and deploy actions with the required `pages: write` and `id-token: write` permissions. The artifact root must contain `index.html`.

If the site returns 404 or a recent change is missing:

1. Check **Actions → Deploy static content to Pages** and confirm the latest run completed successfully.
2. In **Settings → Pages**, ensure the build and deployment source is **GitHub Actions**.
3. Confirm the deployment uses the `main` branch and repository root, and that `index.html` is present at the root.
4. Allow a few minutes for Pages to publish, then reload the public URL.

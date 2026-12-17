# CSBS Timetabling — Graph Coloring Demo

A single-page interactive demonstration of exam timetabling as a graph-coloring problem. Courses are vertices, and an edge represents a pair that must not be scheduled in the same slot. The app includes editable conflict graphs, DSATUR / Welsh–Powell / Greedy coloring demonstrations, a step log, colored schedule, adjacency matrix, weekly reference view, and live graph-property analysis.

## Run locally

Open `conflict_free_timetabling_graph_coloring_engine_prototype.html` directly in a modern browser, or serve this directory with any static web server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## GitHub Pages

The intended deployment is from the repository root, with GitHub Pages configured to deploy using GitHub Actions. The workflow should publish the repository root and be triggered from the `main` branch. The root `index.html` forwards visitors to the full app page.

## Graph theory analysis notes

The live panel reports order and size, degree statistics, isolated/pendant vertices, regularity, connected components, handshaking identity, and exact independence/clique numbers for graphs with at most 18 vertices. The three coloring strategies are heuristics: a valid coloring is not by itself proof that the coloring uses the chromatic number. The app displays the general bounds `ω(G) ≤ χ(G) ≤ Δ(G)+1`.

## Data caveat

Preset course, faculty, room, and weekly timetable information is illustrative project data. Verify all institutional scheduling data and conflict edges with authoritative sources before relying on the generated schedule operationally.

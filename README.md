# Agentic assurance lab: guided demo

A single-page, dependency-free interactive demo of a small independent organization that:

1. develops open, reproducible assurance methods for LLM-based and agentic financial systems,
2. translates results into the language of supervision and policy, and
3. trains and convenes the practitioners who deploy them.

The demo walks through one simulated payments agent: configure it, run seeded tests, read the results as an engineer and as a supervisor, pick a practitioner role, and see the conditions for adoption before a failure.

All results are simulated from the settings you choose. No real model is tested.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file, no build step, no external requests)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Run locally

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

## Host on GitHub Pages

1. Create a new repository on GitHub (for example `assurance-lab`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the root of the `main` branch.
3. Go to Settings, then Pages. Under "Build and deployment", set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

- Tests, thresholds and the mapping to supervisory language: the `T` array and `TH` constant near the top of the `<script>` block.
- Roles and training content: the `ROLES` object.
- Other sectors shown on the final step: the `PREC` array.
- Colors: the CSS variables at the top of the `<style>` block (light and dark values).

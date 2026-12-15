# Five-minute walkthrough outline

Record a team member explaining the project in their own words. Show the running app and code/database as you speak.

- **0:00–0:35 — Question and dataset:** Explain the mobility question and point out the actual fields in this Kaggle competition dataset. Mention that fares and tips are not present.
- **0:35–1:20 — Architecture:** Show the raw ZIP → Python cleaner → SQLite → Flask API → browser dashboard flow. Explain the chosen stack and one schema/index decision.
- **1:20–2:15 — Data preparation:** Show the load report. Explain an exclusion rule, a retained suspicious record, and the distance/speed assumptions.
- **2:15–3:35 — Dashboard:** Apply a date or hour filter, read the hourly and weekday charts, inspect a pickup hotspot, and open the trip table.
- **3:35–4:20 — Manual algorithm:** Walk through the bounded min-heap used for top pickup grid cells, its role, pseudocode, and O(n log k) time / O(k) extra space.
- **4:20–5:00 — Finding and reflection:** Present one measured insight, its limitation, and a real challenge or next step from the team's experience.

Before submission, replace this outline only with your actual recording link in `README.md`, then verify that the link is accessible to the marker.


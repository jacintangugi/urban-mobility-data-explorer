# Urban Mobility Data Explorer — technical report

> Team-authored template. Replace every bracketed prompt with your own decisions and results after running the pipeline. Keep the final report to 2–3 pages and include genuine screenshots from your running application.

## 1. Problem framing and dataset analysis

We built this explorer for [intended user and question]. The source is Kaggle's NYC Taxi Trip Duration training CSV, containing [confirm row count after loading] trips and the fields [summarize the columns you used]. This source does not contain fares, tips, payment types, or road distances.

Data quality observations from our run: [insert actual `load_report.json` counts and any additional checks]. We excluded records when [explain your observed categories and reasons]. We retained and flagged [describe actual suspicious cases]. Our assumptions and their limitations are [explain the broad coordinate envelope, time/duration agreement tolerance, and other choices]. One unexpected observation that changed our design was [your measured observation and the design response].

## 2. System architecture and design decisions

```mermaid
flowchart LR
  A[Raw Kaggle ZIP] --> B[Python stream cleaning and feature pipeline]
  B --> C[(SQLite trips table and indexes)]
  C <--> D[Flask API]
  D <--> E[Browser dashboard]
```

We chose [stack] because [team-specific reasons]. The relational schema stores [fields and derived fields] in [tables and relationships]. We indexed [columns] to support [queries]. The main trade-off was [trade-off considered and why the team chose this design].

## 3. Algorithmic logic and data structures

Our manually implemented algorithm is the bounded binary min-heap in `app.py`, used to select the top `k` pickup grid cells by trip count.

Pseudocode:

```text
for each (cell, trip_count):
    if heap has fewer than k entries:
        insert entry and bubble it upward
    else if entry outranks the root:
        replace root and sift it downward
return heap entries ordered by count
```

For `n` grid cells and a heap limit `k`, runtime is `O(n log k)` and extra memory is `O(k)`. Demonstrate it with this small hand-checkable input: [insert 5–8 cells and counts], `k = [value]`; expected top cells: [work through the result]. Explain why this algorithm is useful for the dashboard: [team explanation].

## 4. Insights and interpretation

For each of three insights, include the actual query or algorithm, a dashboard screenshot/chart, the measured result, and what it means. Avoid causal claims that the dataset cannot support.

### Insight 1 — [short finding]

- Method and filters: [query/algorithm and selection]
- Measured result: [actual value]
- Visual: [insert chart or screenshot]
- Interpretation and limitation: [your explanation]

### Insight 2 — [short finding]

- Method and filters: [query/algorithm and selection]
- Measured result: [actual value]
- Visual: [insert chart or screenshot]
- Interpretation and limitation: [your explanation]

### Insight 3 — [short finding]

- Method and filters: [query/algorithm and selection]
- Measured result: [actual value]
- Visual: [insert chart or screenshot]
- Interpretation and limitation: [your explanation]

## 5. Reflection and future work

Our technical and team challenges were [specific examples and resolutions]. If this were a real product, we would next [data, performance, accessibility, mapping, deployment, privacy, or validation improvements]. Each teammate's coding contribution is recorded in the accompanying participation sheet.


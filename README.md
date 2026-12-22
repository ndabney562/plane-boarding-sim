# Plane Boarding Simulator

[![Screenshot of the boarding simulator](docs/screenshot.png)](https://ndabney562.github.io/plane-boarding-sim/)

**Live Demo:** [ndabney562.github.io/plane-boarding-sim](https://ndabney562.github.io/plane-boarding-sim/)

An interactive 144-passenger single-aisle airplane boarding simulator built with zero external dependencies in HTML5 Canvas and vanilla JavaScript. Compare classic airline boarding strategies side-by-side and watch aisle congestion, overhead-bin stowage delays, and seat-shuffle bottlenecks unfold in real time.

## In plain English

Watch 144 cartoon passengers board a plane three different ways and see which is fastest.

## Strategies Compared
- **Back-to-Front:** Traditional zone boarding (often slower due to clustered aisle congestion).
- **Random:** Unordered boarding baseline.
- **Window-Middle-Aisle (WilMA):** Eliminates seat-shuffle delays within each row.
- **Steffen Optimal:** Interleaved window-to-aisle, alternating-row ordering minimizing both bin and seat interference.

## Run Locally
Open `index.html` directly in any modern browser—no build step or server required.

---
<sub>Part of [Noah Dabney's Engineering Portfolio](https://ndabney562.github.io/) · [GitHub](https://github.com/ndabney562)</sub>

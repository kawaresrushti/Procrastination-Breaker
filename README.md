# Procrastination Breaker

A zero-login, single-page focus timer built with **Flagsmith** for **WeMakeDevs Toggle Wars (Track 1: Test Something Real)**. It runs a live 50/50 A/B experiment to test whether reframing task initiation as a low-commitment **2-minute micro-sprint** increases 60-second sprint completions compared to a traditional **25-minute Pomodoro**.

- **Live Demo:** https://kawaresrushti.github.io/Procrastination-Breaker/
- **Repository:** https://github.com/kawaresrushti/Procrastination-Breaker

---

## How Flagsmith Was Used

1. **Multivariate Feature Flag (`sprint_framing`):**
   Configured in Flagsmith Production with two string variants to dynamically control timer duration and UI copy without redeploying code:
   - `pomodoro_25` (**Control**): Renders *"Deep Focus Mode"* with a 25-minute timer (`25:00`) and *"Start a 25-Minute Pomodoro"* CTA.
   - `micro_2` (**Variant_1**): Renders *"Micro-Sprint Mode"* with a 2-minute timer (`02:00`) and *"Start a 2-Minute Micro-Sprint"* CTA.
2. **Persistent Anonymous Identities (`@flagsmith/flagsmith` Client SDK):**
   On first visit, the app generates a persistent anonymous visitor ID stored in `localStorage` and calls `flagsmith.identify(userId)` with `enableEvents: true` so returning visitors stay consistently bucketed in the same variant.
3. **50/50 Split Experiment (`getExperimentFlag`):**
   Evaluates `flagsmith.getExperimentFlag("sprint_framing")` across 100% of production traffic (50% `Control` / 50% `Variant_1`) to log clean exposure events for the **Micro-Sprint vs Pomodoro Framing** experiment.
4. **Custom Event Tracking & Managed Warehouse Metrics:**
   - Fires `sprint_started` via `flagsmith.trackEvent()` when the user clicks Start.
   - Fires `sprint_60s_completed` and calls `flagsmith.flushEvents()` once the active countdown passes 60 seconds, feeding the **60s Sprint Completed** occurrence metric in Flagsmith's Managed Warehouse.

---

## Setup Steps

### 1. Flagsmith Dashboard Configuration
1. Create a new project in [Flagsmith](https://www.flagsmith.com/) and open the **Production** environment.
2. Create a multivariate feature flag named `sprint_framing` with two string variants: `pomodoro_25` and `micro_2`.
3. Under **Metrics**, create an occurrence-based metric named **60s Sprint Completed** (*Higher is better*) mapped to the event `sprint_60s_completed`.
4. Under **Experiments**, create a new experiment linked to `sprint_framing` with a **50% / 50%** split across **100%** rollout and set **60s Sprint Completed** as the Primary Metric.
5. Copy your **Client-side Environment Key** from **SDK Keys**.

### 2. Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/kawaresrushti/Procrastination-Breaker.git](https://github.com/kawaresrushti/Procrastination-Breaker.git)
   cd Procrastination-Breaker
   ```
2. Open `index.html` (or your main JS file) and ensure your Flagsmith Client-side Environment Key is set in `flagsmith.init({ environmentID: "YOUR_CLIENT_SIDE_KEY", enableEvents: true })`.
3. Serve the static files locally (via VS Code Live Server or Python):
   ```bash
   python -m http.server 8000
   ```
4. Open `http://localhost:8000` in your browser (use fresh Incognito windows to generate new anonymous visitor IDs across variants).

---

## Track 1 Experiment Summary & Results

- **Hypothesis:** Framing the focus button as a 2-minute micro-sprint instead of a 25-minute Pomodoro will increase 60-second sprint completions by at least 20% within 4 days.
- **Traffic Split:** 50% `Control` (`pomodoro_25`) / 50% `Variant_1` (`micro_2`) across 100% of production traffic.
- **Primary Metric:** `60s Sprint Completed` (Occurrence rate).

| Variant | Flag Value | Exposures | 60s Completion Rate | Status |
| :--- | :--- | :---: | :---: | :--- |
| **Control** | `pomodoro_25` | 3 | 66.7% | Baseline |
| **Variant_1** | `micro_2` | 1 | 100.0% | Collecting data |

*Total Enrolled Users: 4. Because sample size is currently small, Flagsmith remains in the `Collecting data` state prior to closing the 95% credible interval.*

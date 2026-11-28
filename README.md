# Procrastination Breaker

A zero-login, single-page browser focus timer built to test whether lowering upfront task commitment helps users start working and push past the critical first 60 seconds.

Live Demo: https://kawaresrushti.github.io/Procrastination-Breaker/

## The Problem and Hypothesis

Many people procrastinate because committing to a traditional 25-minute Pomodoro block feels overwhelming, or they waste time configuring complex productivity apps instead of starting.

Hypothesis: Framing the start button as a low-commitment 2-minute micro-sprint instead of a 25-minute Pomodoro will increase 60-second sprint completions by at least 20% within 4 days.

## How Flagsmith Was Used

1. Multivariate Feature Flag (`sprint_framing`): Dynamically serves two timer and UI copy variants in production without redeploying code:
   - Control (`pomodoro_25`, 50% traffic): "Deep Focus Mode" with a 25-minute timer.
   - Variant_1 (`micro_2`, 50% traffic): "Micro-Sprint Mode" with a 2-minute timer.
2. Identities and Client-Side SDK (`@flagsmith/flagsmith`): Generates a persistent anonymous user ID in `localStorage`, initializes Flagsmith with `enableEvents: true`, calls `flagsmith.identify(userId)`, evaluates `flagsmith.getExperimentFlag("sprint_framing")` to log exposures, and calls `flagsmith.flushEvents()` immediately.
3. Custom Events and Managed Warehouse Metric: Fires `sprint_started` when a session begins and `sprint_60s_completed` when the active timer crosses 60 seconds. Configured `sprint_60s_completed` as an occurrence-based Primary Metric (higher is better) in Flagsmith's Managed Warehouse.

## Experiment Results

- Traffic Split: 50% Control (`pomodoro_25`) / 50% Variant_1 (`micro_2`) across 100% of production visitors
- Enrolled Users: 4 users
- Control (`pomodoro_25`): 3 exposures, 66.7% 60-second completion rate
- Variant_1 (`micro_2`): 1 exposure, 100.0% 60-second completion rate

## Setup Steps

### Prerequisites
- A free Flagsmith account (https://app.flagsmith.com)
- Any static web host or local HTTP server (no build step or backend required)

### 1. Configure Flagsmith
1. Create a new project in Flagsmith and open the Production environment.
2. Under Features, create a multivariate feature flag named `sprint_framing` with two string values: `pomodoro_25` and `micro_2`.
3. Under Metrics, create an occurrence metric named `60s Sprint Completed` linked to the event name `sprint_60s_completed` (set direction to Higher is better).
4. Under Experiments, create a new experiment linked to `sprint_framing` and `60s Sprint Completed` with a 50/50 split between Control (`pomodoro_25`) and Variant_1 (`micro_2`), then start the experiment.
5. Under SDK Keys, copy your Production Client-side Environment Key.

### 2. Run Locally or Deploy
1. Clone this repository:

    git clone https://github.com/kawaresrushti/Procrastination-Breaker.git
    cd Procrastination-Breaker

2. Open `index.html` and set `ENVIRONMENT_ID` to your Flagsmith Client-side Environment Key:

    const ENVIRONMENT_ID = "YOUR_CLIENT_SIDE_ENVIRONMENT_KEY";

3. Open `index.html` in a browser (or deploy the repository to GitHub Pages).

# FIT59 · Road to 59 kg

A simple phone app for a **home-only** (no gym) workout and diet plan for a woman: **90 kg → 59 kg** in about 12 months. It mirrors FIT79: same screens, same day-by-day walk-through and the same tracker, rebuilt for home training and a safe rate of loss.

Open the app: **https://thinkneer.github.io/FIT59/** (once GitHub Pages is switched on, see below).

> **Safety first.** Check with a doctor before starting any plan to lose this much weight, and especially if pregnant, breastfeeding, had a baby in the last year, or with blood pressure, diabetes, thyroid, PCOS, heart, knee or back problems. Stop and get medical help for chest pain or tightness, dizziness, fainting, or breathlessness far beyond the effort. This app is general guidance, not medical advice.

## What it does

- **First open:** asks the starting weight (default 90 kg), the start date and, optionally, height and age (for exact calories; kept on the phone only, never saved to the repo).
- **Week:** Mon upper body, Tue lower body, Wed upper body, Thu lower body, **Fri complete rest**, **Sat long walk + stretching**, **Sun cardio and core**. About 30–40 minutes a session, all at home.
- **Three levels:** Level 1 (months 1–2: body weight, a chair, water bottles), Level 2 (months 3–6: a resistance band and dumbbells, two different upper and lower days, Sunday low-impact intervals), Level 3 (months 7–12: push-ups, split squats with the back foot raised, hip thrusts off the sofa, single-leg work). Deload weeks 8, 16, 24, 32, 40 and 48. **No jumping needed, ever.**
- **A day** walks you through one step at a time: warm-up → exercise 1 → **Done — next** → … → brisk walk → cool-down (with pelvic-floor squeezes). It remembers where you stopped.
- **Each exercise** shows sets, reps, rest time, a small looping animation, how to do it and a safer swap if it hurts. Tap a set circle when you finish it and the rest timer starts on its own. Dumbbell exercises remember the weight you used.
- **Calories and macros** are worked out from your latest weight (see `docs/PLAN.md`), so the targets ease down as you lose. **Meals** (inside each day) follow one weekly timetable; extra items appear by themselves when your target is higher. Tick meals and water glasses as you go.
- **Weight:** update it on Home whenever you weigh. The app tells you if you are **on track, ahead or behind** the path to 59 kg (using your 7-day average once you have 3 weigh-ins in a week), and reminds you that the scale rises around your period.
- **Overall goal** holds the 12-month roadmap, home kit list, calorie maths, diet rules, progression rules, recovery (with a monthly-cycle section) and the tracker (weight history, chart, daily habits).
- Works offline. On the phone, use **Add to Home Screen** to open it like an app. Day and night mode, and a help page behind the **(i)** button.

## Switch on GitHub Pages (one time)

This repo was created **private**. GitHub Pages on a private repo needs a paid GitHub plan, so either:

- make the repo public (**Settings → General → Danger zone → Change visibility**), then
- **Settings → Pages** → Source: **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**. After a minute the app is live at https://thinkneer.github.io/FIT59/

If the repo is public, `progress.json` (weights and workouts, no names) is public too, the same as FIT79.

## Save progress into this repo (one time, on the phone)

Same as FIT79. **Saving** needs a GitHub key once per device:

1. On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories → FIT59**.
3. Permissions: **Contents → Read and write**. Generate and copy the token.
4. In the app: **(i) → Save progress to GitHub**. User and repo are already filled in (`thinkneer` / `FIT59`). Paste the token, tap **Connect and sync**.

The app then saves `progress.json` in batches while you use it, and straight away when you close or switch away. Changes made on two devices are merged. The token stays on the phone and is never written to the repo.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (one file, no database, no outside libraries) |
| `progress.json` | Progress: weigh-ins, finished sessions, weights used, meals, water, habits. Written by the app |
| `docs/PLAN.md` | The plan and all of its logic in plain text: targets, calorie maths, roadmap, workouts, diet, rules |
| `sw.js`, `manifest.webmanifest`, `icon.svg` | Offline support and the home-screen icon |

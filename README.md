# Wi-Fi Sensing Frontend: Motion Source Recognition Module

A React + Vite website for a Wi-Fi CSI sensing team project (five sensing modules). This repository holds the frontend as I built it, extracted from the team repository at the state of 20 Oct 2026. It is a standalone demo and runs without a backend.

## What is real here

- **Module A, Motion Source Recognition** is my module, with its own page and visualisations (`src/modules/motion_source_recognition/`). It recognises whether movement comes from a human, pet, robot or fan, using the public CSI-Bench dataset. The page shows the results from bundled replay data (`data/replay.json`).
- The shared app shell (routing, layout, landing page, page template) is also mine.
- The other four modules (activity, fall, breathing, indoor space) are placeholders with a few sample records. Their real implementations belong to my teammates and are not part of this repository.

## Run it

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # static files in dist/
```

## Notes

- Data comes from CSI-Bench. Check the dataset licence before redistributing the replay data.
- This is a course team project. The original team repository is the reference for the full project.

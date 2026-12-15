# UPSC 2028 Study Log

Personal study log: sessions, stopwatch, newspaper tick, to-dos, calendar heatmap, weekly hours and a syllabus checklist.

The Mission tab tracks the 100-day mission (15 Dec 2026 to 24 Mar 2027): hours against 430 to pass and 500 stretch, answers written by subject (PSIR 1B 80; Indian polity and governance 40, counted as one subject; geography 100; history (ancient, medieval, modern) with art and culture 50, counted as one subject), Prelims PYQs (geography against the full 1995 to 2026 set of 546; history, art and culture against 413 so far: 101 ancient, 92 medieval, 220 art and culture; modern history to be added), and 5 Prelims mocks. Targets and dates sit in the `MISSION` object in `index.html`.

- Single page: `index.html`, served by GitHub Pages.
- Data lives in Supabase (`upsc_days`, `upsc_topics` in the pgp-tracker project), private per user through row level security.
- Sign-in is Google, through Supabase Auth. The site URL must be in the project's Auth redirect allow-list.

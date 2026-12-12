# UPSC 2028 Study Log

Personal study log: sessions, stopwatch, newspaper tick, to-dos, calendar heatmap, weekly hours and a syllabus checklist.

The Mission tab tracks the 100-day mission (14 Dec 2026 to 23 Mar 2027): hours against 430 to pass and 500 stretch, answers written by subject (PSIR 100, geography 100, environment 50), Prelims PYQs against the full sets from 1995 to 2026 (546 geography, 386 environment), and 5 Prelims mocks. Targets and dates sit in the `MISSION` object in `index.html`.

- Single page: `index.html`, served by GitHub Pages.
- Data lives in Supabase (`upsc_days`, `upsc_topics` in the pgp-tracker project), private per user through row level security.
- Sign-in is Google, through Supabase Auth. The site URL must be in the project's Auth redirect allow-list.

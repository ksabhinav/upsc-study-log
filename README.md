# UPSC 2028 Study Log

Personal study log: sessions, stopwatch, newspaper tick, to-dos, calendar heatmap, weekly hours and a syllabus checklist.

The Mission tab tracks the 100-day mission (10 Dec 2026 to 19 Mar 2027): hours against 430 to pass and 500 stretch, answers written by subject (PSIR 100, geography 100, environment 50), geography Prelims PYQs against the 546-question set (1995 to 2026), environment PYQs solved, and 5 Prelims mocks. Targets and dates sit in the `MISSION` object in `index.html`.

- Single page: `index.html`, served by GitHub Pages.
- Data lives in Supabase (`upsc_days`, `upsc_topics` in the pgp-tracker project), private per user through row level security.
- Sign-in is Google, through Supabase Auth. The site URL must be in the project's Auth redirect allow-list.

# UPSC 2028 Study Log

Personal study log: sessions, stopwatch, newspaper tick, to-dos, calendar heatmap, weekly hours and a syllabus checklist.

- Single page: `index.html`, served by GitHub Pages.
- Data lives in Supabase (`upsc_days`, `upsc_topics` in the pgp-tracker project), private per user through row level security.
- Sign-in is Google, through Supabase Auth. The site URL must be in the project's Auth redirect allow-list.

# UPSC 2028 Study Log

Personal study log: sessions, stopwatch, newspaper tick, to-dos, calendar heatmap, weekly hours and a syllabus checklist.

The Mission tab tracks the 100-day mission (22 Dec 2026 to 31 Mar 2027): hours against 430 to pass and 500 stretch, answers written by subject (PSIR 1B 80; Indian polity and governance 40, counted as one subject; geography 100; history (ancient, medieval, modern) with art and culture 50, counted as one subject), Prelims PYQs (geography against the full 1995 to 2026 set of 546; history, art and culture against 734: 101 ancient, 92 medieval, 321 modern, 220 art and culture), and 5 Prelims mocks. Targets and dates sit in the `MISSION` object in `index.html`.

The Mission tab also reads Fifty-Six fitness data (food, weight, runs; logged by chatting with Claude into `sixty/fifty-six/data.csv`) and office work, logged here under the subject "Office work". 100-day fitness targets: 59 kg by 31 Mar 2027 (start = first weigh-in from 22 Dec), 500 km run, 1,800 cal a day (band 1,700 to 1,900) and 100 g protein. They sit in the `FITT` object in `index.html`.

- Single page: `index.html`, served by GitHub Pages.
- Data lives in Supabase (`upsc_days`, `upsc_topics` in the pgp-tracker project), private per user through row level security.
- Sign-in is Google, through Supabase Auth. The site URL must be in the project's Auth redirect allow-list.

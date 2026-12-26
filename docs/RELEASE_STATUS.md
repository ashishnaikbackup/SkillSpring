# SkillSpring — Version 1 release status

Last verified: 1 November 2026

## Public links

- Mastery Hub: https://ashishnaikbackup.github.io/SkillSpring/mastery-hub.html

- UI/UX audit: https://github.com/ashishnaikbackup/SkillSpring/blob/main/docs/UI_UX_AUDIT.md

- Live website: https://ashishnaikbackup.github.io/SkillSpring/
- GitHub repository: https://github.com/ashishnaikbackup/SkillSpring
- Course library: https://ashishnaikbackup.github.io/SkillSpring/courses.html
- Engineering Field Practice Studio: https://ashishnaikbackup.github.io/SkillSpring/engineering-field-studio.html
- Beginner route: https://ashishnaikbackup.github.io/SkillSpring/start-here.html
- Python coding practice: https://ashishnaikbackup.github.io/SkillSpring/python-practice.html
- Multi-language lab: https://ashishnaikbackup.github.io/SkillSpring/polyglot.html
- Power BI capstone: https://ashishnaikbackup.github.io/SkillSpring/powerbi-project.html
- Field Radar: https://ashishnaikbackup.github.io/SkillSpring/field-radar.html

## Engineering foundations update — 1 November 2026

A separate [Engineering Field Practice Studio](https://ashishnaikbackup.github.io/SkillSpring/engineering-field-studio.html) now adds worked examples, editable calculations and automatically checked independent exercises for mechanical statics, civil quantity take-off, chemical mass balance, instrumentation scaling and biomedical dilution mathematics. These are introductory, idealised learning models—not validated designs, medical protocols or a substitute for supervised labs.\n\nA 20-lesson [Engineering Fundamentals course](https://ashishnaikbackup.github.io/SkillSpring/engineering-course.html) is now linked from the course catalogue and electrical/electronics curriculum. It begins with SI units, algebra and physics, then develops circuit laws, components, semiconductor concepts, analog/digital foundations, embedded systems, Verilog/testbenches, FPGA and VLSI verification. The course also adds vector/trigonometry, complex-number phasors, calculus, frequency-domain/Fourier/Laplace intuition, measurement uncertainty and Thevenin/Norton/transient foundations. The electronics practice lab includes series/parallel equivalents, a voltage divider and an RC time-constant calculator. This is a foundation pathway, not full coverage of all engineering disciplines or advanced VLSI specialisations. The new course is included in the 30-course editorial review manifest and remains awaiting human review.

## Mastery Hub update — 1 November 2026

The new [Mastery Hub](https://ashishnaikbackup.github.io/SkillSpring/mastery-hub.html) provides a local learning plan, six-step mastery loop, spaced-revision queue with retry scheduling, deliberate-practice log, weekly checklist and a portfolio evidence gate. Its state is stored in the learner's browser; use Progress Backup to transfer supported local progress between devices.

## Release checklist

| Area | Version 1 delivery | Verification / scope |
|---|---|---|
| Public website | Static SkillSpring site deployed on GitHub Pages | Deployment workflow succeeded and its HTTP smoke tests passed. |
| Learning library | 30 course catalogue entries across 12 learning schools | Catalogue routes, required course data and local links are checked by the static validator. Not every school has a full course yet. |
| Beginner path | Start Here guide, programming logic, 17-module Python course and DSA progression | Dependency order is documented; DSA follows programming fundamentals. |
| Coding practice | 15 Python, 13 JavaScript and 13 SQL/SQLite graded challenges | Python runs through Pyodide; JavaScript runs in a sandboxed browser frame; SQL uses SQLite in the browser. Tracks include checks, hints, example solutions and local progress. |
| Multi-language lab | 26 language/tool choices | Python, JavaScript, HTML/CSS preview and SQLite run in the browser. Twenty-two additional languages have starter files, download and local run instructions; they are not remotely compiled by SkillSpring. |
| Microsoft / workplace tools | Word, PowerPoint, Excel, Power BI, Outlook & Teams, Access and Power Automate courses | Lesson-based introductions and workplace tasks. Power BI also has a separate hands-on retail dashboard project. |
| Power BI project | Three fictional CSV datasets, 36 transactions, modelling and DAX/report brief | Dataset keys and arithmetic are checked by the site validator; project totals are documented for reconciliation. Learners create the PBIX in Power BI Desktop. |
| Learning design research | Benchmark notes from Mimo, Brilliant, freeCodeCamp, Microsoft Learn, Microsoft Applied Skills, Google Skillshop and Exercism | Original teaching patterns are documented; no proprietary lesson text, assets or branding are copied. |
| Field Radar | Daily RSS/Atom headline collection from 14 allowlisted publisher/regulator feeds | At the last verified refresh, 14/14 feeds returned successfully and 14 attributed headlines were published. The collector keeps last-known-good items when a source is unavailable. |
| Course freshness | Push-based course-file change detection plus weekly review-date and official-reference checks | Creates or updates a human review issue naming affected courses/files. The initial review issue currently lists all 30 courses awaiting their first editorial content review. It does not silently rewrite lessons or guarantee semantic correctness. |
| UI / accessibility | Shared cross-page responsive polish layer on all 26 HTML pages, skip links/main landmarks, keyboard focus, reduced-motion support, responsive headers and accessible mobile sidebar controls | Latest quality workflow passed; validator now enforces shared stylesheet, skip links and main landmarks on every page. Manual Android/desktop/screen-reader QA remains outstanding; see [UI/UX audit](UI_UX_AUDIT.md). |
| Documentation | Product vision, master curriculum, Start Here, benchmark, Power BI project, Field Radar policy and course freshness policy | Linked from the repository README and relevant pages. |

## Automation schedules

- **Field Radar refresh:** daily at 02:20 UTC (07:50 India Standard Time), plus refreshes after changes to the source list or collector. Only headline, publisher, date and original HTTPS link are collected.
- **Course freshness review:** weekly on Monday at 03:00 UTC (08:30 India Standard Time), plus checks on pushes to the main branch. Review reminders are human-reviewed before course changes.
- **SkillSpring completion check:** a separate ChatGPT scheduled check is active to notify when its defined acceptance checks are genuinely met. It is not the mechanism that updates course lessons or the Field Radar feed.

## Quality verification

The GitHub Actions quality workflow checks JavaScript syntax, inline scripts, local HTML/Markdown links, course catalogue routes, essential lesson structures, required language/runtime configuration, Python challenge data, Power BI CSV integrity and Field Radar feed integrity.

The Pages deployment workflow separately checks the availability of the home page, Start Here, course library, coding lab, logic course route, Python practice page and assets, Power BI capstone and sample data, Field Radar page and feed JSON. The successful deployment log records the published URL above.

These automated checks are not a substitute for a full manual browser test of every exercise, external runtime, responsive state or third-party product workflow.

## UI/UX polish update — 1 November 2026

A shared `ux-polish.css` layer is now applied exactly once across all 26 public HTML pages. Every page has a skip link and main-content landmark; the dashboard has accessible search/filter labels and mobile sidebar dismissal via backdrop or Escape with `aria-expanded` state. The quality validator enforces these baseline requirements. The full manual QA matrix is documented in [UI_UX_AUDIT.md](UI_UX_AUDIT.md). This is a source-level polish pass, not a claim that every browser/device combination has been manually verified.

## Known limits — do not overstate the release

1. **Curriculum depth:** 30 catalogue entries are published, but the long-term curriculum across all 12 schools is not fully authored to textbook or professional certification depth. Some courses are six-to-eight lesson foundations. The README roadmap identifies the remaining course families and assessment work.
2. **Practice coverage:** Python has 10 graded challenges; JavaScript and SQL/SQLite have eight each. More tasks, broader edge-case coverage and manual browser verification remain worthwhile additions.
3. **IDE scope:** the multi-language lab is a lightweight practice editor. It is not a full IDE with language-server autocomplete, breakpoints, step debugging or guaranteed online compilation for all languages.
4. **Progress:** course and practice progress are stored in browser local storage on the current device. There are no learner accounts or cross-device synchronisation.
5. **Power BI:** SkillSpring supplies fictional data and a detailed project brief; the learner needs Power BI Desktop to create and save the PBIX.
6. **Field Radar:** the news section is a discovery aid, not a comprehensive news service. RSS availability, publisher dates and feed coverage can change. Read original sources before relying on a headline.
7. **Course freshness:** the monitor checks review dates and source URL reachability, not whether a lesson is factually correct or has become semantically outdated. Human review is required.
8. **Outcomes:** SkillSpring is a learning resource, not an accredited qualification or a job guarantee. Learners must independently practise, build projects and demonstrate their skills.

## Recommended first use

1. Open **Start Here** and follow the sequence from digital basics to programming logic.
2. Complete the logic course before rushing into Python syntax or DSA.
3. Work through the Python course and type the examples yourself.
4. Complete the fifteen Python practice challenges without copying the solutions.
5. Learn Git/GitHub and publish small, explained projects.
6. Choose a role pathway; for data/business analysis, complete Excel and the Power BI retail capstone.
7. Use Field Radar to discover changes, but verify important claims at the original source.

**Release decision:** the current Version 1 website and its listed core deliverables are deployed and pass the repository's automated quality and deployment checks. The broader multi-school curriculum, more graded practice tracks, learner accounts and cross-device sync remain future development rather than hidden claims of completion.


## Curriculum expansion — 1 November 2026

- Added [interactive 12-school curriculum map](../curriculum-map.html): eight progressive stages per school, course families, role directions, worked-example expectations, practice outcomes, assessment standards and capstone portfolio projects.
- Added [graded JavaScript and SQL practice](../advanced-practice.html): eight challenges per track, browser-based test checking, starter tasks, hints, example solutions and local progress. JavaScript uses a sandboxed iframe; SQL uses SQLite in the browser with fictional sample data.
- Added validator requirements for both pages, dashboard navigation, all 12 school definitions and at least eight challenges per new track.
- These additions improve curriculum visibility and practical practice but do not close the course-authoring backlog. The 30 existing course entries still need an initial human editorial audit; the remaining course families still need complete lessons, worked solutions, exercises, assessments and projects. See [master curriculum](MASTER_CURRICULUM.md) and [product vision](PRODUCT_VISION.md).


**Assessment behaviour update:** The 12 essential lesson-player courses now require the learner to pass that lesson's knowledge check before marking it complete. Correct answers unlock completion and provide feedback; incorrect answers show the correct answer and prompt a review. This is a per-lesson gate, not yet a multi-question cumulative final exam or a substitute for the course-level assessments still required.


**Open completion tracker:** [Issue #3 — Complete the full 12-school curriculum and practice labs](https://github.com/ashishnaikbackup/SkillSpring/issues/3) tracks the remaining authoring, additional graded labs and release gates. The initial editorial audit of the 30 existing course entries remains separately tracked in [issue #2](https://github.com/ashishnaikbackup/SkillSpring/issues/2).


## Professional mini-labs delivered — 1 November 2026

The [Professional Practice Labs](../professional-labs.html) page now includes five browser-based starter labs: (1) spreadsheet invoice modelling with quantity, price, tax and total validation; (2) descriptive statistics for learner-supplied numeric samples; (3) ideal-resistor Ohm's law and power calculations with safety caveats; (4) IPv4 CIDR subnet/network/broadcast/host calculations; and (5) a UI/UX accessibility and usability review checklist with prioritisation guidance. These are entry-level interactive exercises. They do not replace full spreadsheet assignments, statistical investigations, circuit simulation/HDL verification, network troubleshooting labs or moderated usability testing.


## Course-player fixes and cumulative final assessment — 21 November 2026

- **Fixed: 11 course pages did not render.** C, C++, Java, JavaScript, TypeScript, HTML & CSS, SQL, Personal Finance, Data Science, UI/UX and Spreadsheets crashed in the browser (`m[6].map is not a function`) because the lesson data and the lesson player disagreed on the quiz format. The player now reads the data correctly and gates lesson completion on a passed knowledge check, as the other courses already did.
- **Fixed: the correct quiz answer was always option A** in the essential courses. Option order is now shuffled deterministically per lesson (`assessment.js`).
- **Added: cumulative final assessment** for every course (the lesson-engine, essential-course and Python players). It draws one question from every lesson, reshuffles on each attempt, uses a 70% pass mark, lists lessons to review and stores the best result in the browser. It tests recall only; it is not a certificate and does not replace practical projects.
- **Added: validator guard.** `scripts/validate-site.mjs` now checks the lesson-engine data shape and that every course page loads `assessment.js`, so this class of silent breakage fails CI.
- **Removed a dead reference** (`https://www.ti.com/lit/`, HTTP 404) from the engineering course's review sources. Replace it with a verified TI or equivalent source during the human review.
- Verified with a headless-browser pass over all 29 lesson-player pages (no page errors, correct answer position varies, final assessment scores and saves). This is automated checking, not the manual device and screen-reader QA still outstanding.
- **Fixed: Python module 2 never rendered.** A quiz option containing the text `<!--` was inserted as raw HTML and swallowed the rest of the page. Quiz text is now escaped, and the Python course also gets shuffled options and the final assessment.
- **Expanded:** Java and TypeScript each gain two lessons (Java: inheritance/interfaces/polymorphism and JUnit testing/debugging; TypeScript: classes/enums/utility types and typing APIs and errors safely), now 7 lessons each. Like all course content, these still await human subject-expert review.


## Light mode and further course depth — 21 November 2026

- **Light/dark theme** on all 26 pages: a toggle (bottom-right) remembers the choice on the device and follows the system setting until the learner picks one. `theme.js` sets the theme before first paint; the light theme flips page lightness while preserving hue and leaves images, video and canvas unchanged. The validator requires `theme.js` on every page. Checked visually on the dashboard, a lesson-engine course, an essential course and the Python practice page; the full manual contrast and screen-reader pass is still outstanding.
- **New lessons (one each):** SQL (subqueries, CTEs and window functions), JavaScript (testing and debugging), Data Science (correlation, sampling and simple models), C (multiple files, headers and building), HTML & CSS (responsive images, performance and search basics). Java and TypeScript were expanded earlier today. These lessons are AI-drafted and await human subject-expert review before `lastReviewed` is set.


## More lesson depth — 21 November 2026

C++ (templates, lambdas and STL algorithms), UI/UX (content design, microcopy and error states), Spreadsheets (lookups, dynamic arrays and error handling) and Personal Finance (tax basics, records and fraud safety; education only, not tax advice) each gain a lesson. All 11 lesson-engine courses now have 7 lessons; the platform has about 242 lessons across 30 courses. These lessons are AI-drafted and await human subject-expert review; no `lastReviewed` dates were set.


## Reviewer packets — 21 November 2026

Added `scripts/export-review-packets.mjs`, `docs/REVIEWER_GUIDE.md` and 30 generated packets in `docs/review-packets/` (one per course: all lessons, examples, tasks, quiz answers, official sources and a checklist). This removes the setup work for the human review in issue #2. No course has been marked reviewed; the validator requires a packet for every course in the manifest.


## Practical rubric and five more lessons — 21 November 2026

- **Practical project rubric** under every course's final assessment: five criteria (meets the brief, correctness and evidence, quality and clarity, explanation, reflection) rated Not yet to Strong, saved on the device, with advice to have a mentor confirm. It is a self-assessment; it does not replace human judgement of the project. Checked in all three players and in both themes (axe: no serious violations).
- **New lessons:** Git (undoing mistakes: stash, amend, revert, reset), IT Foundations (Linux command line), Foundational Maths (growth, exponents and logarithms), Business (pricing, break-even and forecasting) and Microsoft Access (joins, totals and parameter queries). AI-drafted, pending expert review; review packets regenerated.


## Four more lessons — 21 November 2026

Outlook (rules, search and shared mailboxes), Power Automate (expressions, dynamic content and testing), Productivity (weekly review and habit design) and Creative Skills (accessible and inclusive creative work) each gain a lesson, bringing the platform to about 251 lessons across 30 courses. AI-drafted, pending expert review; review packets regenerated.


## Eight more lessons for placement-critical courses — 21 November 2026

SQL (data modelling and constraints; performance, EXPLAIN and set operations), JavaScript (scope, closures and classes; JSON, storage and a small app), C (dynamic memory and ownership; safe strings, sorting and function pointers) and Data Science (combining tables and tidy data; experiments, A/B tests and dashboards) each gain two lessons, bringing the platform to about 259 lessons. The C, JavaScript, SQLite and pandas examples were executed and their stated outputs confirmed. Still AI-drafted and pending expert review; packets regenerated.


## Seven more lessons — 22 November 2026

Java (generics, collections and streams; records, enums and clear modelling), TypeScript (generics and discriminated unions; tooling: tsconfig, linting and tests), HTML & CSS (maintainable CSS: variables, themes and DevTools) and Excel (dynamic arrays, XLOOKUP and LET; what-if analysis) gain lessons, bringing the platform to about 266 lessons. The Java and TypeScript examples were compiled and run and their stated outputs confirmed; the Goal Seek figure was recalculated. Still AI-drafted and pending expert review; packets regenerated.


## Seven more lessons — 22 November 2026 (second batch)

C++ (classes, RAII and smart pointers; compiled and run under AddressSanitizer), UI/UX (research, usability testing and success measures), Spreadsheets (charts, pivot summaries and dashboards), Personal Finance (investing basics: risk, diversification and costs; education only, not advice; the compounding figures were recalculated), HTML & CSS (layout patterns), Word (templates, styles and mail merge) and PowerPoint (presenting: timing, presenter view and handouts) each gain a lesson, bringing the platform to about 273 lessons. Still AI-drafted and pending expert review; packets regenerated. No human review had been recorded as of this update.


## Nine more lessons — 22 November 2026 (third batch)

Every essential course that had only 7 lessons gains one: Outlook (high-volume email), Access (importing, linking and data quality), Power Automate (connectors, data operations and reusable patterns), Git (branching strategies, reviews and releases; commands run in a sandbox repository), Business (marketing funnels and customer metrics; figures recalculated), IT Foundations (DNS, DHCP and network troubleshooting), Maths (statistics in practice; mean and median recalculated), Creative Skills (video and audio editing workflow) and Productivity (deliberate practice and feedback). The platform now has about 282 lessons and every course has at least 8. Still AI-drafted and pending expert review; packets regenerated.


## Capstone project briefs and an engineering-page fix — 22 November 2026

- **Capstone project briefs for all 30 courses** (`capstone-briefs.js`), shown under each final assessment above the rubric: a fictional scenario, what to build, the evidence to submit and a stretch goal. The validator requires a complete brief for every course in the manifest. Briefs are AI-drafted and pending expert review, like the lessons.
- **Fixed: the Engineering course page opened the Microsoft Word course.** `engineering-course.html` had no course parameter, so the shared player fell back to Word. The page now declares its course, and the validator checks it.
- Browser checks: all 30 course pages show the brief and rubric; axe reports no serious violations in light and dark on sampled pages.


## Eight more lessons and briefs in review packets — 22 November 2026

- **Review packets now include each course's capstone brief** and a checklist item asking the reviewer to judge whether it is realistic, clear and fairly assessable.
- **Eight new lessons:** C++ (inheritance, virtual functions and polymorphism; compiled and run under AddressSanitizer), Personal Finance (credit, loans and EMI mathematics; education only; EMI figures recalculated), UI/UX (information architecture and navigation), Spreadsheets (validation, protection and collaboration), Word (forms, content controls and macro safety), PowerPoint (pitching a proposal), Power BI (time intelligence and date tables in DAX) and Interview Skills (networking, referrals and follow-up). The platform has about 290 lessons and every course has at least 9. Still AI-drafted and pending expert review; the DAX has not been run in Power BI Desktop and should be tested by the reviewer.


## Graded practice labs: 5 JavaScript and 5 SQL challenges added — 22 November 2026

- **Advanced practice now has 13 JavaScript and 13 SQL challenges** (was 8 each). New JavaScript: unique sorted values, safe average, word frequency, palindrome check and async fallback on rejection. New SQL: ROUND/AVG, top-N with LIMIT, HAVING, subquery and JOIN + aggregate.
- **Verified before shipping:** every reference solution passes its own tests (JavaScript run under Node; SQL run in SQLite against the same seed data as the in-browser sql.js database) and every starter fails them, so a learner cannot pass without writing code. Not yet exercised in a real browser against the CDN-hosted sql.js; reviewer should click through each new challenge once.


## Python practice: 5 more graded challenges — 22 November 2026

- **Python practice now has 15 challenges** (was 10): text cleaning, list comprehensions, dictionary counting, exception handling and sorting records. Each reference solution passes its tests and each starter fails them (checked in CPython with the same assertion style the page uses). Not yet run through Pyodide in a browser; a reviewer should click through each new challenge once.


## Three more lessons (SQL, JavaScript) — 22 November 2026

- **SQL gains two lessons:** dates, text functions and CASE; views, transactions and safe data changes. The example queries were run in SQLite and the stated outputs match (monthly paid totals, view contents, CHECK-constraint rejection).
- **JavaScript gains one lesson:** errors, validation and defensive code (try/catch/finally, custom Error subclass, re-throwing). The example was run in Node and the printed output matches.
- SQL now has 11 lessons and JavaScript 10; the platform has about 293. All browser checks pass on all 30 course pages. Still AI-drafted and pending expert review; review packets regenerated.


## Deploy workflow: unique artifact name per attempt — 22 November 2026

- Re-running only the failed jobs of the Pages deploy repeatedly failed with "Multiple artifacts named github-pages". The upload and deploy steps now use `github-pages-<run_attempt>`, so a re-run no longer collides with the first attempt's artifact. Untested until the next failed-then-retried deploy; if this merge's own deploy fails for a different reason, revert this change.


## Worked reference examples for four capstone briefs — 22 November 2026

- **Python, C, JavaScript and SQL briefs now include a collapsible worked reference example** (core logic only, shown after the learner reads the brief). All code was run before publishing: the Python summary on a CSV with a bad row, the C marks manager under `-Wall -Wextra` with AddressSanitizer and UBSan, the JavaScript task logic with a Node assertion test, and the SQL schema, window-function query and index plan in SQLite. Outputs shown on the page are the real outputs.
- Examples are deliberately partial (no README, tests for Python, DOM wiring, or the full set of five SQL questions) so the project stays the learner's to build. The validator checks that any example is complete. Other 26 briefs have no example yet; still AI-drafted and pending expert review.


## Worked examples for C++, Java, TypeScript and Data; wrap-up status — 22 November 2026

- **Four more capstone briefs have a worked reference example** (10 of 30 now): C++ (class, vector, lambdas; g++ with AddressSanitizer/UBSan), Java (encapsulation and a checked exception; compiled and run), TypeScript (union, type guard, generic store, Result type; `tsc --strict`, plus a real compile error the types prevent) and Data (pandas cleaning and summary; run). Outputs on the page are the real outputs.

### Where the project stands (wrap-up)

**Done and verified by automation:** platform and navigation, light/dark theme, 30 courses with 9–11+ lessons each (about 293 lessons), a cumulative final assessment with review list and a capstone brief and rubric on every course, 41 graded practice challenges (15 Python, 13 JavaScript, 13 SQL), worked examples for 10 briefs, reviewer packets for all 30 courses, validator, browser/accessibility QA and deploy workflows.

**Cannot be finished by an AI in this repository (needs people):** expert review of all 30 courses (only a human sets `lastReviewed`/`reviewStatus`), manual phone and screen-reader testing, and mentor feedback on real learner projects. Until then every lesson, quiz and brief is AI-drafted and pending review, and the site says so.

**Optional later expansion (not required for v1):** lessons toward 14 per course, worked examples for the other 20 briefs, and new course families (frontend frameworks, ML basics, cloud security).


## Worked examples for Web, Finance and Git briefs — 22 November 2026

- **Three more briefs have worked reference examples (13 of 30):** Web (a portfolio page checked with axe-core in light and dark at 320 pixels: no violations, no horizontal scroll), Personal Finance (fictional figures with spreadsheet formulas recalculated in Python: 20% savings rate, 17 months to a six-month emergency fund, compound growth, EMI 10,379.18; education only) and Git (a command sequence that was run in a scratch repository and produces a real merge conflict).
- Still partial by design; the other 17 briefs have no example. AI-drafted, pending expert review.


## Four more lessons (C, Java, TypeScript, Data) — 22 November 2026

- **C:** enums, bit flags and compact state (compiled with `-Wall -Wextra`, run under AddressSanitizer and UBSan). **Java:** Optional and null safety (compiled and run). **TypeScript:** mapped and conditional types (`tsc --strict`, with a reproduced readonly compile error). **Data:** dates, time series and rolling averages (run with pandas; printed values match).
- C, Java, TypeScript and Data now have 10 lessons each; the platform has about 297. All 30 course pages pass the browser checks. AI-drafted, pending expert review; packets regenerated.


## Worked examples for DSA, Logic and Vibe Coding briefs — 23 November 2026

- **Three more briefs have worked reference examples (16 of 30):** DSA (stack, hash lookup and BFS with assertion tests and a list-versus-set timing comparison), Logic (one problem solved two ways and cross-checked on normal, boundary and invalid cases) and Vibe Coding (an AI-style SQL-injection mistake, the parameterised fix and a test that shows the difference). All code was run; outputs are real. Timing output is printed as a comparison, not exact times, because speeds vary by machine.
- Still partial by design; 14 briefs have no example. AI-drafted, pending expert review.


## Four more lessons (C, C++, Java, Web) — 23 November 2026

- **C:** linked lists and pointer manipulation (gcc `-Wall -Wextra` with AddressSanitizer and UBSan, no errors). **C++:** copy, move semantics and the rule of five (same sanitizer run; printed output matches). **Java:** sorting with comparators and functional interfaces (compiled and run). **Web:** motion, transitions and `prefers-reduced-motion` (checked in headless Chromium with the preference set both ways).
- C, C++, Java and Web now have 11, 11, 11 and 10 lessons; the platform has about 301. All 30 course pages pass the browser checks. AI-drafted, pending expert review; packets regenerated.


## Project wrapped for v1 — 23 November 2026

Authoring is paused at a stable v1. See [HANDOFF.md](HANDOFF.md) for what exists, what only people can do, and known notes.


## Two more lessons (Git, Maths) — 23 November 2026

- **Git:** finding bugs with bisect, tags and releases; the bisect run was reproduced in a scratch repository and found the planted bad commit. **Maths:** counting, combinations and the binomial model; every figure (C(5,2) = 10, 0.3125, 0.875, 1/6) was recalculated. Both courses now have 9 lessons and a 9-question final assessment; the platform has about 303 lessons. All 30 course pages pass the browser checks. AI-drafted, pending expert review; packets regenerated.


## One more lesson (Excel) — 23 November 2026

- **Excel:** conditional totals, SUMPRODUCT and INDEX/MATCH. The sample formulas were built in a workbook, recalculated in LibreOffice and matched an independent Python check (13 North units, revenue 790, book price 40, a not-found message and one zero-unit row). Excel now has 11 lessons and an 11-question final assessment. Not opened in Microsoft Excel itself; a reviewer should confirm. AI-drafted, pending expert review; packets regenerated.


## Two more lessons (Access, Business) — 23 November 2026

- **Access:** unmatched records, outer joins and summary queries (logic run in SQLite on sample data; Nz is Access's COALESCE; not opened in Microsoft Access itself). **Business:** cash flow, working capital and runway (all figures recalculated; education only, not financial advice). Both courses now have 9 lessons and a 9-question final assessment; the platform has about 306 lessons. All 30 course pages pass the browser checks. AI-drafted, pending expert review; packets regenerated.


## One more lesson (IT) — 23 November 2026

- **IT Foundations:** backups, integrity checks and recovery (3-2-1 rule, SHA-256 checksums, recovery objectives). The commands were run in a scratch folder: archive verified OK, restore identical, and a damaged copy failed the check. IT now has 9 lessons; the platform has about 307. All 30 course pages pass the browser checks. AI-drafted, pending expert review; packets regenerated.


## Final close-out — 23 November 2026

v1 is complete and deployed (about 307 lessons, 41 graded challenges, 16 worked brief examples). Remaining work is human review, manual QA and mentor feedback; see [HANDOFF.md](HANDOFF.md).


## Site basics added — 25 December 2026

- **Gaps found in a post-wrap audit:** no favicon (every page requested a missing icon), 11 pages without a meta description (all lesson-engine course pages and the essential-course page), no custom 404 page, no `robots.txt` or `sitemap.xml`.
- **Added:** `favicon.svg` linked from every page, descriptions on every page, a styled `404.html` with the skip link and theme, `robots.txt` and `sitemap.xml` (assumes the public URL `https://ashishnaikbackup.github.io/SkillSpring/`; update if the site moves). The validator now fails if a page lacks an icon or description, if those four files are missing, or if the sitemap omits a page.
- No course content changed. Internal links were checked: none broken. Review status is unchanged: AI-drafted, pending expert review.


## Freshness refresh for the 30-day courses — 25 December 2026

- **Why:** Power BI, Power Automate and AI-Assisted Coding have 30-day review intervals and had not been touched since October. A web check of Microsoft's 2026 monthly summaries and release plans and of 2026 developer sources found real changes the lessons did not mention.
- **Added one lesson to each:** Power BI (Copilot and AI features, PBIR/TMDL project formats, keeping Desktop updated), Power Automate (Copilot and agents, classic versus modern designer, when to use AI versus plain steps, human review) and AI-Assisted Coding (AGENTS.md, MCP, agent skills, spec-driven development and their security risks). Each lesson tells learners to confirm details in current documentation; product names, previews and licences change monthly.
- **Sources:** added Power BI "What's new" and the Model Context Protocol site to the review manifest. Review dates are unchanged: a human reviewer still has to verify these courses and set `lastReviewed`. Power BI, Power Automate and AI-Assisted Coding should be reviewed first.


## Deploy auto-retry — 26 December 2026

- A deploy on 26 December failed with "No artifacts named github-pages-1 were found" even though the upload step succeeded: a transient GitHub artifact-lookup failure (the site itself stayed live through the branch-based Pages build). A full re-run fixes it, so the workflow now has a `retry-on-transient-failure` job that re-runs the whole run, up to two extra attempts, after a failed deploy. If the deploy fails three times, it stops and the failure email still arrives; check githubstatus.com and re-run manually.

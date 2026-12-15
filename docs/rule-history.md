# Rule history

The rules are in `CLAUDE.md` (and `docs/program-rules.md` for the generator); this is where a new rule's quote and story go. Everything before 2026-11-05 is in `docs/claude-md-archive-2026-11-05.md`; the org-wide rules' stories are in claude-agent-backend `docs/org-rules-history.md`.

## 2026-11-11 — Tests that ship to prod read only what prod has
Henrik, after a Push to Prod failed: "promotion to prod fails" … "add claude.md rule for all repos to make sure you dont repeat this again (it has happened multiple times). Also write tests to make sure this cannot be repeated!"
Workout prod PR #334 (https://github.com/ViritasOrg/workout/pull/334) failed because the promoted `tests/test_frontend.js` read `.github/workflows/promote-to-prod.yml`, which prod does not have (ENOENT). Earlier instances of the same class in Peptide Tracker: `inj-writer.js` (2026-08-20), `inject-sites.jpg` (2026-10-03), retired images (2026-10-22). The guard: `tests/test_promote_workflow.js` in both staging apps runs the real "Sync files into prod branch" step against a fake prod repo holding only prod's own files and checks statically that every file the promoted tests read is in the resulting tree (seconds, no GitHub; a first version re-ran the whole suite, which Henrik rejected: "we cant have a added 5-8min step").

## 2026-11-11: obvious behaviour is not a question
Asked whether a Gym equipment list should change the programs and whether a Home list change rebuilds Home programs, Henrik: "1 obviously yes (how else would this work)? 2. Obviously yes 3. Yes we start like that".

## 2026-11-15: no Peptide Tracker lines on the Workout charts
Henrik: "also remove the dotted lines with protocol info from peptide tracker totally out of the Training app". The Volume, Strength, Exercise and Weight charts drew a dashed line per stack milestone (and, on Weight, a line per TRT injection) fetched from `/stack-milestones` and `/peptide-log`. The fetcher and every drawing of them were removed. In the same session: the Exercise tab's "No logged sets for this exercise yet." box showed permanently, because the stylesheet had no rule hiding `#exp-empty.hidden` (nor `#exp-charts.hidden`).

## 2026-12-15: Deploy cards on par
Henrik: "I want the workout app to have the same deploy fedback as the peptide tracker, and add rules to repos to keep these on par", then "Also add if prod has latest staging or not, in red if not updated". Workout had no "Prod is running" line and gave up watching a push after 5 minutes (prod CI alone takes longer), reporting a push that went on to land as "Timed out". Both apps now share the block; rule in `CLAUDE.md` Working rules.

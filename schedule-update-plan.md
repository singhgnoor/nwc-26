# Schedule update plan: final programme (1 Dec 2026)

**Source:** `NWC 2026 Programme Schedule.pdf` (3 pages), sent by Dr. Surya Kant Sahdeo on 1 Dec 2026, 5:37 pm, with the note: "timings changed, a session added after the inauguration, add speakers accordingly".
**Replaces:** V6 *Tentative* Programme Schedule (18 Nov). The new PDF no longer says "Tentative".
**Site files compared:** `content/content.en.json` (`days`, `speakers`, `event`), `build_site.py`, `tests/test_build.py`, `content-tracker.md`.

> Rules this plan follows (from the tracker and `build_site.py`):
> - Portal content is copied **word for word** from the source document. **We do not write new text.** Anything the PDF doesn't give goes on the questions list (§7).
> - The site spells it **"Wellbeing" / "wellbeing" (no hyphen)**. This was decided on 27 Nov and the build enforces it (`WELL_BEING` in `build_site.py:105`). The PDF uses "Well-being", so normalise to "wellbeing" when copying.
> - Only speakers with status `confirmed` or `ex-officio` appear on the live site.

---

## 1. Summary of what changed

1. **New session added.** The new Session 2 is **"Panel Discussion on GURUSETU"**, 10:15–11:00. It is preceded by an A/V presentation on GURUSETU.
2. **Inaugural session reworked.** It is renamed to **"Inaugural Ceremony & Launch of GURUSETU (Digital unveiling & Short Video)"** and has a new speaker list. **Shri Pralhad Joshi and Ms. Deepti Gaur Mukerjee no longer appear anywhere in the PDF.**
3. **Day 1 timings shift.** Everything from 10:15 onwards moves by 35 to 60 minutes. Lunch moves to 13:55, and the Gala Dinner to 20:00.
4. **Day 1 sessions renumbered 2→3 … 10→11.** Day 2 sessions are renumbered 11→12 … 15→16. **Day 2 timings are unchanged.**
5. **Three new speakers:** Prof. Sudhir K. Jain, Prof. S. Vaidhyasubramaniam and Prof. Sudarshan Iyengar. **Sh Syed Ekram Rizwi** now has firm slots (S1 and S5).
6. **Designation and role wording changes:** Ananya Syal, Jitendra Nagpal, Nancy Sahni, the Panel I moderator label, the S1 Welcome and Vote of Thanks, and the Ice-breaker title.

---

## 2. Day 1: Sunday, 6 December 2026 (old vs new)

| New # | Old # | Item | Old time | **New time** | Other changes |
|---|---|---|---|---|---|
| none | none | Registration \| Welcome of Guests \| Tea | 08:30–09:30 | 08:30–09:30 | none |
| **1** | 1 | Inaugural Ceremony → **Inaugural Ceremony & Launch of GURUSETU** | 09:30–10:15 | 09:30–10:15 | Retitled; subtitle "(Digital unveiling & Short Video)". New speaker list (see §4). Welcome by Sahdeo. Vote of Thanks **unnamed**. |
| **2** | NEW | **Panel Discussion on GURUSETU** | none | **10:15–11:00** | **New session.** Moderator: Prof. Sudarshan Iyengar. Panel: Jain, Vaidhyasubramaniam, D. K. Sharma. Note: "preceded by an A/V presentation on GURUSETU". **No brief in the PDF.** |
| **3** | 2 | Wellness Exhibition Tour | 10:15–11:20 | **11:00–12:00** | Shortened from 65 to 60 min. Subtitle is the same. |
| **4** | 3 | Presentation on IIT Ropar's Wellness Ecosystem | 11:20–11:30 | **12:00–12:10** | PDF: "Dean, Student Affairs, IIT Ropar". The site shows Dr. Puneet Pasricha (*Associate* Dean). See Q5. |
| **5** | 4 | Presentation on initiatives of the Dept. of Higher Education | 11:30–11:45 | **12:10–12:25** | PDF names "Sh Syed Ekram Rizwi, JS **/** Shri Devendra Kumar Sharma, Director" (either/or). The site has `speakers: []`. See Q4. |
| **6** | 5 | Panel Discussion I (social connectedness…) | 11:45–12:30 | **12:25–13:10** | Moderator label: "Speaker and Moderator" → **"Moderator"**. Ananya Syal's designation changes (see §4). |
| **7** | 6 | Symposium (science of sleep, nutrition, lifestyle) | 12:30–13:15 | **13:10–13:55** | "Speaker and Moderator" stays. Nagpal designation (see §4). |
| none | none | Lunch | 13:15–14:00 | **13:55–14:45** | Lengthened from 45 to 50 min. |
| **8** | 7 | Ice-breaking Session | 14:00–14:15 | **14:45–15:00** | Title shortened to **"Ice-breaking Session"**, dropping "(followed by a briefing on the breakaway sessions)". The V1 brief still mentions the briefing. See Q8. |
| **9** | 8 | Panel Discussion II (campus mental health ecosystem) | 14:15–15:00 | **15:00–15:45** | Speakers unchanged. |
| **10** | 9 | Panel Discussion III (social media, digital decluttering) | 15:00–15:45 | **15:45–16:30** | Speakers unchanged. |
| none | none | Tea Break | 15:45–16:00 | **16:30–16:45** | none |
| **11** | 10 | Four Parallel Breakaway Sessions | 16:00–16:45 | **16:45–17:30** | PDF lists the groups as Dean Student Affairs / Faculty / Counsellors / Students. Brief unchanged. |
| (11) | (10) | Presentation of Stakeholder Deliberations | 16:45–17:30 | **17:30–18:15** | Still part of the same session number. |
| none | none | Networking and Social Interaction | 17:30–18:00 | **18:15–19:00** | Lengthened from 30 to 45 min. |
| none | none | Cultural Programme | 18:00–19:00 | **19:00–20:00** | none |
| none | none | Gala Dinner | 19:00 onwards | **20:00 onwards** | none |

Contiguity check: each new end time equals the next start time, all the way from 08:30 to 20:00. A script verified this (§8).

## 3. Day 2: Monday, 7 December 2026 (renumber only)

| Time (unchanged) | Item | Old # | **New #** | Other changes |
|---|---|---|---|---|
| 06.30 / 07.00 | Yoga \| Campus Walk | none | none | none |
| 09:30–10:00 | Focused Workshop I | 11 | **12** | PDF still lists "Clinical Psychologist from IIT Ropar or a participating institution" (unnamed, so not shown). See Q9. |
| 10:00–10:30 | Focused Workshop II | 12 | **13** | none |
| 10:30–10:45 | Tea Break | none | none | none |
| 10:45–12:45 | Student Presentations | 13 | **14** | none |
| 12:45–13:15 | Presentations by Three Identified CFIs | 14 | **15** | none |
| 13:15–14:00 | Valedictory Session | 15 | **16** | Speakers and Vote of Thanks (Tripathy) unchanged |
| 14:00 | Lunch and Networking | none | none | none |

---

## 4. Speakers

### 4a. Add (new entries in `speakers`)
| Proposed ID | Name (as in PDF) | Designation / institution (as in PDF) | Sessions | Status | Photo |
|---|---|---|---|---|---|
| `sudhir-k-jain` | Prof. Sudhir K. Jain | Chairperson, National Committee for GURUSETU | S1, S2 | `confirmed`? (Q2) | **missing** (neutral avatar until received) |
| `s-vaidhyasubramaniam` | Prof. S. Vaidhyasubramaniam | Member, National Committee for GURUSETU | S1, S2 | `confirmed`? (Q2) | **missing** |
| `sudarshan-iyengar` | Prof. Sudarshan Iyengar | IIT Ropar (PDF gives no designation) | S2 moderator | `ex-officio` (IIT Ropar faculty, same as Parwinder Singh and Dhiraj Mahajan) | **missing** |

Notes:
- The S1 designation reads "Member National Committee" (no comma). Use the S2 form, "Member, National Committee".
- The PDF spells it "Prof Sudarshan Iyengar" (no full stop). Use "Prof." for consistency with the site.

### 4b. Update existing entries
| ID | Field | Current | New (per PDF) | Note |
|---|---|---|---|---|
| `syed-ekram-rizwi` | `status` | `tbc` (hidden on the live site) | `confirmed` | He is now named in S1 (no "/"). **Without this change he will not appear on the site.** No photo, so he shows the neutral avatar. Spelling "Rizwi" vs "Rizvi" is still unconfirmed (tracker Q4). |
| `ananya-syal` | `designation` / `institution` | "Assistant Professor in OB and HRM Area" / "IIM Amritsar" | "Chairperson, Student Affairs" / "Indian Institute of Management Amritsar" | Already in V6 2A. The site kept the older wording on purpose? See Q6. |
| `jitendra-nagpal` | `designation` | "Director" | **conflict in PDF:** S1 and S7 say "Sr Psychiatrist & Program Director"; S12 and S16 say "Director" | There is only one entry. Default: keep "Director". See Q7. |
| `nancy-sahni` | none | "Chief Dietician & HOD…" | PDF: "PGIMER, Chandigarh (Speaker on Nutrition)" | Keep the current, fuller designation. No change. |

### 4c. Remove from the programme (keep the entries until confirmed)
| ID | Where used now | New PDF |
|---|---|---|
| `pralhad-joshi` | S1 speakers, Day 1 `dignitaries` (lead card) | **Not in the PDF** |
| `deepti-gaur-mukerjee` | S1 speakers, Day 1 `dignitaries` | **Not in the PDF** |

⚠️ **This is the most visible change on the site** (the Minister is currently the lead card in section 03). Do it only after Surya sir confirms (Q1). Keep both `speakers` entries in the JSON either way. Unreferenced entries are harmless, and keeping them makes a revert trivial.

### 4d. Session speaker lists (new)

> **Interim rule for S1 and the Day 1 dignitaries (until Q1 is answered).** These stay **exactly as in V6**: title "Inaugural Ceremony", Pralhad, Deepti and Ahuja, with Vote of Thanks by Sahdeo. Everything else in this plan can ship. Once Sir confirms, apply the S1 row below, §4e and the S1 tests in §6.4 together, as one change. **Never ship a hybrid**, for example the new GURUSETU title with the Minister still listed. That would match neither source.

| Session | `moderator` / `moderatorRole` | `speakers` (in PDF order) | `voteOfThanks` |
|---|---|---|---|
| S1 (**after Q1**) | `surya-kant-sahdeo` / **"Welcome"** | `rajeev-ahuja`, `sudhir-k-jain`, `s-vaidhyasubramaniam`, `jitendra-nagpal`, `syed-ekram-rizwi` | **`null`** (PDF: "Vote of Thanks", no name). See Q3. |
| S1 (interim) | none | `pralhad-joshi`, `deepti-gaur-mukerjee`, `rajeev-ahuja` (V6, unchanged) | `surya-kant-sahdeo` |
| S2 (new) | `sudarshan-iyengar` / (default "Moderator") | `sudhir-k-jain`, `s-vaidhyasubramaniam`, `devendra-kumar-sharma` | none |
| S3 Exhibition | none | none | none |
| S4 IIT Ropar | none | `puneet-pasricha` (pending Q5) | none |
| S5 DoHE | none | `syed-ekram-rizwi`, `devendra-kumar-sharma` (either/or; pending Q4) | none |
| S6 Panel I | `ananya-syal` / **remove `moderatorRole`** | `asha-banu-soletti`, `tony-thomas` | none |
| S7–S11, Day 2 | unchanged | unchanged | unchanged |

**Decision: Welcome role.** The schema has no `welcome` field. Use `moderator` with `moderatorRole: "Welcome"`. `session_people()` (`build_site.py:860`) renders the moderator first, under whatever label `moderatorRole` gives. That produces exactly the PDF order: Welcome → guests → Vote of Thanks. No schema change is needed.

### 4e. Day 1 "dignitaries" row (section 03 lead card + side cards)
- Current: `pralhad-joshi`, `deepti-gaur-mukerjee`, `rajeev-ahuja`, labelled "Inaugural Ceremony".
- **Interim:** unchanged (V6), as set out in §4d.
- **After Q1, proposed:** `syed-ekram-rizwi`, `sudhir-k-jain`, `s-vaidhyasubramaniam`, `rajeev-ahuja`. This is the S1 guest list minus Nagpal, who is already a Day 2 dignitary and speaks in S7. Rizwi leads as the seniormost Government official. Order to be confirmed (Q1).
- Label: change `dignitariesLabel` to **"Inaugural Ceremony & Launch of GURUSETU"**, or keep "Inaugural Ceremony" (it fits the card better). Default: keep it short.
- ⚠️ Four dignitaries (one lead card plus three side cards) is one more than today. Check the `.dignitaries__side` layout at mobile and desktop widths.
- ⚠️ The lead card would show a **neutral avatar** if Rizwi has no photo. If photos haven't arrived by build time, lead with `rajeev-ahuja` (who has a photo) instead.

---

## 5. Session IDs and anchors

**Decision: renumber the IDs so they match the printed session numbers** (`s1`…`s16`, and `s10-presentations` → `s11-presentations`).
- Why: the site's anchors (`#session-s12`, `#details-s12`; see `static/js/main.js:30`) should match "Session 12" as printed. Out-of-step IDs would trip up whoever edits the JSON next.
- Cost: any old shared deep link to a specific session now points one session earlier. That's acceptable five days before the event, since the main links go to the page and day tabs.
- How: rename from the highest number down (`s15→s16`, `s14→s15` … `s2→s3`), then insert the new `s2`, so no ID ever collides. Break IDs (`d1-lunch`, `d1-tea`, etc.) don't change.

---

## 6. Files to change

1. **`content-tracker.md` first** (the tracker is the source of truth for portal text):
   - Log the new PDF as the current programme source, replacing V6, and mark it **final** (not "Tentative").
   - Rewrite 2A (Day 1) and 2B (Day 2) from the PDF. Add a "2F. What changed from V6 to final (1 Dec)" section, using §1–§3 of this plan.
   - Update roster 3A: add the three new people and update Rizwi's status. Update section 10's open questions (Q4, Q5 and Q8 are still open), and add the decision log and change log entries.
   - ⚠️ **The tracker is stale on spelling.** Its ROOT block (17 Nov) still says "Well-being" overrides everything, and its Decision log has no entry for the 27 Nov switch to "Wellbeing" that `build_site.py:105` enforces. Add that entry and fix the ROOT block, so the next editor doesn't re-hyphenate the text.
2. **Copy the PDF** into the repo next to the V6 docx: `imgaes/NWC 2026 Programme Schedule (final, 01.12.2026).pdf`.
3. **`content/content.en.json`:**
   - `days[0].sessions`: retitle S1, insert S2, renumber and retime as in §2, apply the speaker changes in §4d, and update the Ice-breaker title.
   - `days[0].dignitaries` (+ maybe `dignitariesLabel`): see §4e.
   - `days[1].sessions`: renumber only.
   - `speakers`: add 3 (§4a) and update Rizwi, plus Ananya and Nagpal if agreed (§4b).
   - `event.programmeNote`: "Programme is tentative and subject to change." → remove it (set to `null`, which the schema allows) or soften it to "Programme subject to minor changes." Default: **set to `null`**, since the PDF is final. See Q10.
   - `ui.sections` programme intro ("Panel discussions, a symposium, focused workshops…"): still accurate, no change.
4. **`tests/test_build.py`**, which will fail as is:
   - Lines 88, 251 and 342–348 assert that Pralhad and Deepti are shown, lead S1 and are in Day 1 dignitaries. **Change these only with the Q1 change set.** Under the interim rule they still pass. Keep the *spelling* tests (331–339, `MISSPELLINGS`); they don't depend on the programme.
   - **Line 597 (`test_session_with_nothing_to_expand_is_plain`) WILL break.** It takes `s2` and expects `data-type="exhibition"`, and after renumbering the exhibition is `s3`. Change `"s2"` → `"s3"`.
   - **Lines 427–432 (`test_bad_times_fail`) WILL break.** The expected message hard-codes "s6): start 12:30", and the new S6 starts at 12:25. Update the message.
   - **Lines 434–442 (`test_overlap_fails_unless_parallel`) likely breaks.** The test sets S9 to 14:30–15:45, which now starts *before* S8 (14:45). That trips the out-of-order check instead of the overlap check, and the "parallel" half of the test then fails. Fix: overlap S10 with S9 instead, e.g. `s10` = 15:30–16:30 against `s9` 15:00–15:45, and update the comment.
   - Line 459 (`sessions[3].number`) and line 687 (`sessions[1].start`) index by position. The new S2 (inserted at index 2) shifts index 3 from S3 IIT Ropar to S2 GURUSETU. Check the expected message strings.
   - Other tests mutate `s2`/`s3`/`s5`/`s8` briefs or speakers generically. They should survive, but run the full suite.
5. **`tools/check_states.py:59`**: its photo list starts with `pralhad-joshi-352`. The file still exists, so the check is fine, but update the list if the Minister is dropped.
6. **Photos**: add `static/img/speakers/<id>-{128,208,352}.webp` for the new people when received (`tools/prepare_photos.py` + `tools/photo_map.json`). Until then `photo: null` shows the neutral avatar, which is supported (`portrait()`, `build_site.py:706`).
7. **Structured data**: the Event JSON-LD (`performer`, `subEvent`, around `build_site.py:1250`) is generated from the content, so nothing to edit by hand. Check it in the built `site/index.html`.

---

## 7. Questions for Surya sir (paste-ready)

> Sir, a few doubts before we update the site with the final schedule:
> 1. **Hon'ble Minister Shri Pralhad Joshi and Secretary Ms. Deepti Gaur Mukerjee** are not in the new schedule. Should we remove them from the Inaugural Session and from the dignitaries on the site? If yes, who should be the lead dignitaries on Day 1, and in what order? (We propose: Sh Syed Ekram Rizwi, Prof. Sudhir K. Jain, Prof. S. Vaidhyasubramaniam, Prof. Rajeev Ahuja.)
> 2. Are **Prof. Sudhir K. Jain, Prof. S. Vaidhyasubramaniam and Prof. Sudarshan Iyengar** confirmed? Could you share their **photos**, and Prof. Iyengar's designation?
> 3. Inaugural Session: who gives the **Vote of Thanks**? (The schedule leaves it blank. Earlier it was you.)
> 4. Session 5 (DoHE presentation): will it be **Sh Syed Ekram Rizwi or Shri Devendra Kumar Sharma**, or both? And is it **Rizwi or Rizvi**?
> 5. Session 4 (IIT Ropar's Wellness Ecosystem): should we continue to show **Dr. Puneet Pasricha**, or the name of the Dean, Student Affairs?
> 6. Dr. Ananya Syal: should we show "**Chairperson, Student Affairs, IIM Amritsar**" (as in the schedule) instead of "Assistant Professor in OB and HRM Area"?
> 7. Dr. Jitendra Nagpal: Day 1 says "**Sr Psychiatrist & Program Director**", Day 2 says "**Director**", Expressions India. Which one should the site use?
> 8. Is there a **short write-up (brief)** for the new **Panel Discussion on GURUSETU**, and should the Inaugural Session brief now mention the GURUSETU launch? The Ice-breaker no longer mentions the breakaway briefing. Should we drop that line from its brief too?
> 9. Focused Workshop I: is the **clinical psychologist** named yet?
> 10. Can we now remove "**Programme is tentative and subject to change**" from the site?

**Until he answers, these defaults apply (decide and document):**

| Q | Default |
|---|---|
| Q1 | Freeze S1 and the Day 1 dignitaries at V6 (see the interim rule in §4d). Everything else ships. |
| Q2 | Add all three as `confirmed` (Jain, Vaidhyasubramaniam) and `ex-officio` (Iyengar), with no photo. Reason: the nodal officer's final schedule names them, which counts as evidence they're confirmed. Prof. Jain and Prof. Vaidhyasubramaniam appear only on the S2 card until S1 is unfrozen. |
| Q3 | `voteOfThanks: null`. |
| Q4 | List both speakers, as the PDF does. |
| Q5 | Keep Pasricha. |
| Q6 | Keep the current wording. |
| Q7 | Keep "Director". |
| Q8 | Show S2 with no brief, keep the existing briefs, and drop the Ice-breaker's title suffix only. |
| Q9 | Leave the psychologist out. |
| Q10 | Set `programmeNote` to `null`. |

**Wording to confirm yourself (not for Sir):** "GURUSETU" is all caps in the PDF, so keep it all caps.

---

## 8. Verification checklist (after the edit)

- [ ] `python build_site.py --check` passes. It covers the schema, unknown speaker IDs, overlapping or out-of-order times, the "Wellbeing" spelling and session-number uniqueness.
- [ ] `python -m unittest` passes, after the test updates in §6.4.
- [ ] A script confirms that Day 1 times are contiguous from 08:30 to 20:00 and that numbers run 1–11 on Day 1 and 12–16 on Day 2. Verified for this plan with the PDF times: 18 rows, no gaps.
- [ ] Go through the PDF row by row against the built page: every time, title, subtitle and name, in PDF order.
- [ ] The section 03 dignitaries render correctly with 4 cards and with photo-less avatars, at 375px and on desktop.
- [ ] The S1 card shows Welcome → 5 speakers, with no Vote of Thanks line (if null).
- [ ] The S2 card shows the moderator, 3 panellists and the A/V note (put the note in `subtitle` or the brief, per Q8).
- [ ] `--include-unconfirmed` preview shows nobody unexpectedly held back.
- [ ] The JSON-LD in `site/index.html` lists the new sub-event and performers.
- [ ] Day 2's auto-selected tab and the `#details-sNN` deep links still work (`main.js`).

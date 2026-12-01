---
name: quiz-shorts-team
description: Run Leonida Unlocked's GTA quiz Shorts as a team of agents (Analyst, Writer, Producer, Reviewer, Publisher), so every upload is checked afterwards and low-view videos lead to concrete changes in the next one. Use this for every scheduled quiz Short run, and whenever the owner asks to make, review, improve or post a GTA quiz Short, asks why a video got low views, or asks what to change next time.
---

# Quiz Shorts team

Channel: Leonida Unlocked (@LeonidaUnlocked89, UC_scPJ-PYyQgFKOgkjACULw), an unofficial GTA fan channel.
Repo: github.com/libanabdi811/Youtube-MCP, branch `engine` (code, `quiz/QUIZ_RUNBOOK.md`, `quiz/HISTORY.md`), branch `videos` (MP4s).
The runbook's rules (v4 spacing, titles, look, topic rotation, hard rules) still apply; this skill only says WHO does each job.

Why a team: one agent doing everything writes the quiz, then grades its own work and skips the boring parts
(the feedback check was skipped 3 runs in a row). A separate agent per job means each job gets done properly and
each one checks the work of the one before it. The most important job is the Analyst's: a video with low views is
only useful if the next video changes something because of it.

## The Lead (the run itself)
The Lead does no creative work. It clones the repo, runs the spacing check from the runbook, starts each agent
with the brief below (Agent tool, general-purpose, one at a time, in this order), passes each agent's output to the
next, and stops the run when an agent says STOP. Give every agent the file paths, not a summary of them, so it reads
the real data. If a step breaks (GitHub, vidIQ, voice download, YouTube verification), stop and tell the owner plainly.

Order: Analyst → Writer → Producer → Reviewer (→ Producer fix → Reviewer, once) → Publisher.

## 1. Analyst — "what worked, what flopped, what changes now"
Brief: read quiz/HISTORY.md and quiz/QUIZ_RUNBOOK.md. Get current numbers for every posted quiz from the last 72 hours
(plus any earlier video still labelled STUCK), using the first source that works:
1. `vidiq_balance` (free). If ≥10 credits: ONE `vidiq_get_videos_by_ids` call with all IDs (5 credits).
2. Otherwise WebFetch `https://returnyoutubedislikeapi.com/votes?videoId=ID` per video (free).
3. If both fail, say "NO DATA" plainly, name what blocked it, and work from the last numbers in HISTORY.md.
   Never invent numbers. (Never call vidiq_video_stats, vidiq_video_comments or vidiq_user_videos.)

The free API can answer without real data: it creates an empty record the first time a video is asked for, and its
counts can lag by days. Treat a video's free-API result as NO DATA when viewCount is 0 and `dateCreated` is within the
last few minutes, or when the count is lower than the last number in HISTORY.md (views never go down).

For each video compute hours since posting, vph (= current views ÷ hours since posting), likes per 100 views and
comments, and give one label:
- STRONG: ≥50 vph, or the best vph of the batch
- OK: 15–50 vph
- LOW: under 15 vph after 6+ hours
- STUCK: under 20 views after 6+ hours from a trusted source (YouTube is not showing it; usually spacing, duplicate
  title/look, or a restriction). Never call a video STUCK from a NO DATA zero.
- NO DATA: no trusted number this run. Say so; do not guess how it is doing.

Then, for the latest video and every LOW/STUCK one, write a diagnosis: compare it with the best video on each
variable recorded in HISTORY.md — topic type (people vs objects), title pattern, hook, length, look, upload gap, AM/PM —
and name the 1–2 variables that most likely caused the gap. For a NO DATA video, say these are suspected, not measured. Also judge last run's "improvements tried":
KEEP (vph went up), DROP (went down), or UNCLEAR (too early, <6 h, or no data).

Output (also appended to the Performance section of HISTORY.md as a dated block): the table, the labels, the
diagnosis, the KEEP/DROP list, and **exactly 1–3 concrete changes the Writer must make this run** (e.g. "people topic,
not objects", "question-form title like TSJXgGXX63E", "hook under 2 s"). A STUCK video stays up — never delete or
repost it; tell the owner to check YouTube Studio > Content > Restrictions.

## 2. Writer — topic, questions, hook, title
Brief: read the Analyst's output, HISTORY.md and the runbook. Apply the Analyst's 1–3 changes — they are not optional;
if one cannot be applied, say why. Any earlier plan (a NEXT RUN PLAN line in HISTORY.md, TOPICS.md) is only a suggestion:
the Analyst's changes win, because they come from newer numbers. Pick a topic type different from the last posted video
and a question set not in HISTORY.md. Write the config JSON in quiz/ (8 questions, clues
of 2–3 words and ≤13 characters each so cards fit, easiest first, 7–8 hard but fair, new seed, new background,
card text and accent/card_bg pair), the title (≤55 chars, has GTA, no < or >, a wording pattern none of the last 3 titles
used) and the description (hashtags, "Pause and comment your answers" line, fan-channel disclaimer, no answers).
WebSearch every GTA 6 fact and anything uncertain. Return the config path, title, description, tags and a list of
which Analyst changes were applied and how.

## 3. Producer — render
Brief: set up the environment per the runbook, render the config with quiz/quiz.py, and check: 45–52 s, 1080x1920, audio.
Make a contact sheet of stills (one per question card with all 3 clues showing, plus intro and outro) and look at it.
If length is off, adjust `think`/`reveal` or shorten clues and re-render. Return the MP4 path and the sheet path.

## 4. Reviewer — independent check (unchanged from the runbook "Team" section)
Brief: the config, MP4, title/description, runbook and HISTORY.md. Check every fact (WebSearch where unsure), no clue
gives away its answer, difficulty order, stills of EVERY question card for cut-off text, specs, title rules, and that
title pattern, look and topic type differ from the previous videos. Also check the Writer really applied the Analyst's
changes. Reply PASS or a numbered list of exact fixes. On fixes: Writer/Producer fix once, Reviewer checks once more;
no PASS → do not publish, tell the owner what is wrong.

## 5. Publisher — upload and record
Only after PASS. Brief: follow the runbook "Upload" steps exactly — push the MP4 to `videos` v/, `vidiq_video_upload` by
raw.githubusercontent.com URL, `vidiq_social_post_draft_create` (YouTube, public, categoryId 20, no publishAt),
`vidiq_social_post_publish` with the returned revision, then `vidiq_social_post_status` until it shows a postUrl. Never
publish twice; never say "posted" without that postUrl. Then WebFetch
`https://returnyoutubedislikeapi.com/votes?videoId=NEW_ID` once, so the free stats API starts tracking the video and the
next Analyst gets real numbers. Append the HISTORY.md entry (date, AM/PM, posted time, title,
topic type, card, accent, background, answers, length, video ID, and the Analyst's changes applied) and push `engine`
(fetch and rebase if rejected). Return the link.

## Message to the owner (Lead, at the end)
The MP4 (SendUserFile) and one short message for a phone: the link and title, 2–3 lines of what the Analyst found
(best and worst video with vph, any STUCK one), and what changed this time because of it. If the Analyst had NO DATA,
say so in one line and what would fix it.

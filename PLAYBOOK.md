# Singles Life — daily social playbook

This repo holds the images and videos for Singles Life's social posts (Facebook, Instagram, TikTok, YouTube), scheduled through Metricool
(brand "Singles-Life", blogId 7158515, timezone America/Chicago). Images must stay public: Metricool and
Instagram fetch them from `https://raw.githubusercontent.com/bburrows71/singleslife-media/main/...`.

## Brand
- Singles Life (singles-life.app): a practical toolkit for people living on their own: bill reminders,
  safety check-ins, home maintenance reminders. Tagline: "Single life, made simple."
- Audience: adults running a household alone, including people newly single or post-divorce.
- Voice: honest, plainspoken, reassuring, a little dry. Not cutesy, not preachy, no "self-care queen" talk.
  Talk like a capable friend. Short sentences. No invented statistics, studies, quotes or app features.
  Only mention app features listed above.

## Content sources (use these, not generic tips)
Every post is built from the owner's own material, quoting or closely paraphrasing it. Never invent facts.
- singles-life.app articles: budgeting.html, after-divorce.html, habits.html, live-alone-safely.html,
  living-alone-checklist.html, letting-go-of-things.html, misdirected-destruction.html,
  root-of-misdirected-destruction.html, pattern-quiz.html, root-cause-reflection.html,
  breaking-the-cycles.html, life-harvest.html, going-in-the-right-direction.html, truth-makes-you-free.html,
  single-life-research.html (added 2026-10-03),
  the-loop-that-keeps-you-stuck.html (added 2026-10-09),
  the-wisdom-of-speaking-less.html (seen 2026-10-10 in the owner's own Metricool draft; not yet read by Claude) (blog index: singles-life.app/blog.html — check for new ones).
- Unattended runs may be unable to WebFetch singles-life.app (permission prompt unanswered). If so, skip the slot
  rather than write from memory, and tell the owner. (2026-10-09: Oct 10 evening was filled later the same day. 2026-10-10: blocked again for singles-life.app AND
  thinkific; Oct 11 left empty. 2026-10-12: blocked again for both; Oct 13 left empty. 2026-10-13: blocked again for both; Oct 14 left empty. 2026-10-14: blocked again for both; Oct 15 left empty. 2026-10-15: blocked again for both; Oct 16 left empty. 2026-10-16 (first WEEKLY run): blocked again for both; Oct 17-23 left empty. 2026-10-23 (weekly run): blocked again for both; Oct 24-30 left empty. 2026-10-26 (Monday report): still blocked. 2026-10-30 (weekly run): blocked again for both; Oct 31-Nov 6 left empty. 2026-11-02 (Monday report): still blocked. 2026-11-06 (weekly run): blocked again for both; Nov 7-13 left empty. 2026-11-13 (weekly run): blocked again for both; Nov 14-20 left empty. 2026-11-16 (Monday report): still blocked. 2026-11-20 (weekly run): blocked again (singles-life.app); Nov 21-27 left empty. 2026-11-23 (Monday report): still blocked. 2026-11-27 (weekly run): blocked again for both; Nov 28-Dec 4 left empty. 2026-11-30 (Monday report): fetch not attempted (report-only run). 2026-12-04 (weekly run): blocked again for both; Dec 5-11 left empty. 2026-12-07 (Monday report): fetch not attempted (report-only run). 2026-12-11 (weekly run): blocked again for both (WebFetch approval timed out; site not in search index; shell proxy refuses singles-life.app); Dec 12-18 left empty. 2026-12-14 (Monday report): fetch not attempted (report-only run). 2026-12-18 (weekly run): blocked again for both (WebFetch approval timed out; WebSearch finds nothing on singles-life.app; shell proxy 403 'host not allowed'); Dec 19-25 left empty. 2026-12-25 (weekly run): blocked again for both (WebFetch approval withdrawn; WebSearch finds neither site; shell proxy 403); Dec 26-Jan 1 left empty. 2027-01-01 (weekly run): blocked again for both (WebFetch approval withdrawn; WebSearch finds neither site); Jan 2-8 left empty.)
  Fix options: approve web fetches for singles-life.app + the Thinkific URL in the task's settings, or commit the
  article text into a `sources/` folder here so runs can read it from the repo.
- The Freedom Paradox course (Thinkific, $129): bill-s-site-680c.thinkific.com/products/courses/the-freedom-paradox
  Modules: The Invisible Wall; The Roots of Withdrawal; The Retaliation Trap; Redefining Freedom vs. Connection;
  The Integration Blueprint. Bonuses: workbooks, Emergency Toolkit, self-assessment quiz, partner guide,
  90-day follow-up module, private community (Freedom Paradox Circle). Free preview available.
  Headline: "Stop Chasing. Stop Withdrawing. Start Connecting." Course posts 1-2x per week max.
- Each caption ends with the article URL (or course URL) followed by "(link in bio)" — the Instagram bio links to singles-life.app/blog.html. Slides say "on the blog at singles-life.app"
  rather than long URLs.

## No book-based posts (owner, 2026-10-19)
- Never build a post on ideas from books or outside authors Claude hasn't read (e.g. Tony Robbins, Ryan Holiday), even if an article mentions them.
  Use only Bill's own words and explanations.

## Brand separation (owner, 2026-10-19)
- Never post Pathways to Good Life content here: no pathways2goodlife.com links or Journal posts, nothing from pathways/ (its posts, sources or slides),
  no #pathwaystogoodlife, and no cognitive-neuroscience / brain-science posts (that topic belongs to Pathways). Only ever schedule to blogId 7158515; never to 7226677 (Pathways).

## Networks (from 2026-10-03: Claude runs the whole Metricool brand)
- Connected in Metricool: Facebook Page, Instagram (singleslife71), TikTok (singles.life4), YouTube.
- Every slot gets TWO Metricool posts at the same hour:
  1. Image post -> facebook + instagram (slides as a carousel/single image).
  2. Video post -> tiktok + youtube (Short): `python3 make_video.py posts/X` turns the same slides into a
     1080x1920 MP4 (4s per slide, crossfade, silent track). Caption = hook + 2-3 lines + "singles-life.app" +
     5 hashtags (no long URLs; they aren't clickable there). youtubeData: type short, privacy public,
     title = hook (<= 90 chars) + " #shorts", 5-8 tags, category PEOPLE_BLOGS, madeForKids false.
     tiktokData: PUBLIC_TO_EVERYONE, commercialContentOwnBrand true, title = short hook, autoAddMusic false.
  Also add instagram to the video post as a regular REEL that stays out of the grid:
     instagramData {"type":"REEL","showReelOnFeed":false,"isAiGenerated":false}.
     (2026-10-05: Instagram rejected TRIAL_REEL because singleslife71 doesn't have enough followers yet, and
     Metricool then emailed the owner to post by hand. Do NOT use TRIAL_REEL.)
  3. Story (MAIN slot only) -> instagram + facebook, 1 hour after the main post: media = the cover slide (01.jpg),
     instagramData {"type":"STORY"}, facebookData {"type":"STORY"}, and NO text field (stories have no caption).
- First comment: on every image post (facebook + instagram) set firstCommentText to
  "Read the full piece: <article or course URL>" so Facebook gets a clickable link right under the post.
- Threads / LinkedIn / Pinterest: not connected yet. When getBrandSettings shows threads or linkedin, add them
  to the image post. Pinterest needs a board name written here first.

## Weekly report (Mondays)
Pull the last 7 days for facebook, instagram, tiktok and youtube with getAnalyticsAvailableMetrics /
getAnalyticsDataByMetrics. Write reports/YYYY-MM-DD.md: followers gained, reach/views, engagement, top 3 posts
and why, what to do more/less of. Update "What's working" at the bottom of this file. Never invent numbers.
Put a 5-line plain-English summary at the top of that run's final report (the owner gets it as a push notification).

## Approval
Owner switched to AUTO-POSTING on 2026-10-03: posts are created with draft false, autoPublish true.
The owner can still edit or delete anything in the Metricool planner before it goes out.

## Cadence
- FLOOD (runs through 2026-10-15, posts through 2026-10-16): 2 posts per day.
  Morning main post (carousel or single, ~9-12 AM best hour) + evening post (~6-8 PM best hour):
  a single statement, checklist or 2-3 slide mini carousel from a DIFFERENT source than that day's main post.
- WEEKLY (from Friday 2026-10-16): every Friday, fill the next 7 days with 1 post per day.

## Content pillars (rotate; never the same pillar two days running)
1. Home upkeep: seasonal checklists, quick fixes, what to keep on hand.
2. Money on one income: budgeting, bills, saving, splitting nothing with anyone.
3. Safety when you live alone: check-ins, emergency info, locks, letting someone know.
4. Solo routines & habits: cooking for one, weekly resets, keeping the place running.
5. Starting over: practical first steps after a breakup/divorce/move; tone is steady, never mopey.
6. Letting go / minimalism: owning less, decluttering, making space yours.

## Weekly format rhythm for main posts (America/Chicago)
- Mon, Wed, Fri, Sun: carousel (5-7 slides: cover, 3-4 point slides or a checklist, cta).
- Tue, Thu, Sat: single image (statement or checklist), sometimes a 2-3 slide mini carousel.
- Tie in the calendar where it is natural (season, month start = bills, holidays, daylight saving).

## Caption rules
- Hook line first, 3-6 short lines of value, then a soft CTA (save / share / singles-life.app).
- Instagram: 5-8 relevant hashtags at the end. Facebook: 0-2 hashtags.
- Same images go to both networks; captions are written once, hashtags trimmed for Facebook if posting
  as separate posts. When posting both in one Metricool post, use the Instagram caption with 5 hashtags.

## How a day is produced
1. Read `log.json` (newest last) so topics and hooks don't repeat within 30 days.
2. Write `posts/YYYY-MM-DD/spec.json` (see render.py docstring for slide types) and the caption.
3. `python3 render.py posts/YYYY-MM-DD/spec.json posts/YYYY-MM-DD` → JPEGs 1080x1350.
4. Look at the images; fix any overflow or awkward wrap before publishing.
5. Commit + push to main. Confirm each raw URL returns 200.
6. Schedule in Metricool with createScheduledPost: providers facebook + instagram, media = raw URLs in
   slide order, instagramData.type POST, facebookData.type POST, autoPublish true, at the best hour from
   getBestTimeToPostByNetwork (instagram) for that date, between 9 AM and 7 PM.
7. Append an entry to `log.json` and push.

## What's working
- 2026-10-05: Not enough data yet (first posts went live Oct 4). Facebook/Instagram image posts, stories and
  TikTok/YouTube Shorts all publish fine; Instagram Trial Reels fail (follower requirement). Report: reports/2026-10-05.md
- 2026-10-12 (week Oct 5-11): TikTok carries reach (~1,300 views, +1 follower); Instagram feed posts reach only 3-6
  people each, off-grid Reels reach more; Facebook near zero. Best by far: the Misdirected Destruction question hook
  ("Ever blown up something that was actually working?": 311 TikTok + 155 IG Reel views). Pattern / self-recognition
  hooks beat checklists; single statement slides work well as video. Budgeting did best on YouTube (120 views).
  Report: reports/2026-10-12.md
- 2026-10-26 (week Oct 19-25): nothing published since Oct 10 (source fetches blocked), so no new learnings. Old content still
  trickles: TikTok 38 views, IG 4, FB 5, YT 3; followers IG 52, TikTok 7, FB 3, YT 50. Oct 12 conclusions stand untested.
  Report: reports/2026-10-26.md
- 2026-11-02 (week Oct 26-Nov 1): third straight week with nothing published (sources still blocked). Old content nearly flat:
  TikTok 6 views, FB 2, YT 1, IG 0 reach; IG followers 52 -> 51, others flat (TikTok 7, FB 3, YT 50). No new learnings.
  Report: reports/2026-11-02.md
- 2026-11-09 (week Nov 2-8): fourth straight week with nothing published (sources still blocked). IG followers rose anyway 51 -> 55
  (13 views, 8 reached); TikTok 7 -> 8 (1 view); FB flat at 3 (0 activity); YT flat at 50 (1 view). No new learnings.
  Report: reports/2026-11-09.md
- 2026-11-16 (week Nov 9-15): fifth straight week with nothing published (sources still blocked). IG followers 55 -> 54, 0 reach;
  TikTok flat at 8 (8 views on old videos); FB flat at 3 (2 media views); YT flat at 50 (0 views). No new learnings.
  Report: reports/2026-11-16.md
- 2026-11-23 (week Nov 16-22): sixth straight week with nothing published (sources still blocked). IG followers 54 -> 53 (2 views, 1 reached);
  TikTok 8 -> 9 (30 views on old videos); FB 3 -> 4 (4 page views); YT flat at 50 (6 views). No new learnings.
  Report: reports/2026-11-23.md
- 2026-11-30 (week Nov 23-29): seventh straight week with nothing published (sources blocked on the Nov 27 run). IG flat at 53 (82 views, 2 reached on Nov 26);
  TikTok flat at 9 (23 views, 4 likes on old videos); FB flat at 4 (1 media view); YT flat at 50 (0 views). No new learnings.
  Report: reports/2026-11-30.md
- 2026-12-07 (week Nov 30-Dec 6): eighth straight week with nothing published (sources blocked on the Dec 4 run). IG followers 53 -> 52, 0 reach;
  TikTok flat at 9 (5 views on old videos, 0 likes); FB flat at 4 (3 page views, 8 media views); YT flat at 50 (1 view). No new learnings.
  Report: reports/2026-12-07.md
- 2026-12-14 (week Dec 7-13): ninth straight week with nothing published (sources blocked on the Dec 11 run). IG followers 52 -> 50 (5 views, 2 reached);
  TikTok flat at 9 (1 view on old videos); FB flat at 4 (3 page views, 2 media views); YT flat at 50 (0 views). No new learnings.
  Report: reports/2026-12-14.md
- 2026-12-21 (week Dec 14-20): tenth week with nothing published (sources still blocked). TikTok 6 views from old videos, FB 3 media
  views and +1 follower (4 -> 5), IG 0 reach (50 flat), YT 0 (50 flat). No new learnings. Report: reports/2026-12-21.md
- 2026-12-28 (week Dec 21-27): eleventh week with nothing published (sources still blocked). TikTok 3 views from old videos, FB 3 media
  views (5 flat), IG 0 reach (50 flat), YT 1 view (50 flat). No new learnings. Report: reports/2026-12-28.md

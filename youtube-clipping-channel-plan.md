# YouTube Clipping Channel — 30-Day Launch Plan

## Context
Goal: start a clipping channel covering the biggest streamers/vloggers (male and female), post 2–3 clips/day for 30 days, automate as much as possible with Claude Code, and get paid as early as possible. This plan covers setup, content, automation, monetization, and the policy traps that kill most clipping channels.

---

## 1. Know the Rules First (most clip channels fail here)

**YouTube Partner Program (YPP) thresholds**
| Tier | Requirement | What it unlocks |
|---|---|---|
| Tier 1 | 500 subs + 3 public uploads in 90 days + (3,000 long-form watch hours in 12 months **OR** 3M Shorts views in 90 days) | Memberships, Super Thanks, Shopping |
| Full YPP | 1,000 subs + (4,000 long-form watch hours in 12 months **OR** 10M Shorts views in 90 days) | **Ad revenue** |

- Shorts views do **not** count toward watch hours. Pick a lane (see §3).
- You need 2-Step Verification on, an AdSense account, and you must be 18+ (or use a guardian's AdSense account).

**The "reused / inauthentic content" policy.** This is the #1 reason clip channels get rejected from YPP. Raw re-uploads of someone else's stream will be denied monetization even with millions of views. Every clip has to add something of your own:
- Burned-in captions with your own style
- A text hook or title card in the first second
- Context: who, what happened, why it matters (text, or a voiceover now and then)
- Edits: zooms, cuts, reaction or meme inserts, sound effects
- A recognizable, consistent brand look (font, colors, outro)

**Copyright.** Three strikes and the channel is terminated.
- **Best move: clip streamers who openly allow it.** Many big streamers (Kai Cenat, IShowSpeed, Adin Ross, xQc and others) welcome clippers. Many also run **paid clipping programs**, mostly through **Whop "Content Rewards"** campaigns, which pay per 1,000 views. Check each streamer's Discord, X/Twitter, or Whop page.
- Avoid clips that are mostly copyrighted music, movies, or sports broadcasts the streamer was watching. Those get Content ID claims.
- Don't make misleading or defamatory titles about real people.

**Ad-friendliness.** Heavy swearing in the first 7 seconds, sexual content, or violence limits ads. Pick moments that are funny, shocking, or wholesome, not explicit.

---

## 2. Channel Setup (Day 0, ~2 hours)
1. **Name:** broad and brandable, not tied to one streamer (e.g. "StreamVault", "ClipCentral"; check it's free). Then you can switch creators when trends change.
2. Logo, banner, and thumbnail template: **Canva (free)**.
3. Channel description: "Daily clips of the biggest streamers: Kai, Speed, Pokimane, Valkyrae…", plus a line crediting original creators.
4. Turn on 2FA and verify your phone (unlocks custom thumbnails and longer videos).
5. Create matching **TikTok, Instagram Reels, and Facebook** accounts with the same name. Cross-posting the same clip is free extra reach and income.
6. Join the Whop clipping campaigns for streamers you'll cover (income from day 1).

---

## 3. Content Strategy

**Format: Shorts-first, with one weekly long-form video**
- **Daily:** 2–3 vertical Shorts (20–50 s), each one moment with a strong hook.
- **Weekly (optional, recommended):** one 8–12 min horizontal compilation, e.g. "Best of Kai Cenat This Week". This builds watch hours, which pay far more per view than Shorts.

**Streamer roster (rotate for variety; double down on whatever performs)**
- **Male:** Kai Cenat, IShowSpeed, xQc, Adin Ross, Jynxzi, CaseOh, Duke Dennis, Fanum, Sketch, MrBeast (vlogs)
- **Female:** Pokimane, Valkyrae, Emiru, QTCinderella, Sommer Ray, Alinity, Fanfan, Kkatamina
- Skip creators who forbid clipping or whose content is mostly explicit. It isn't ad-safe.

**What makes a clip go viral**
- **Speed:** post within hours of a moment happening. Clippers compete on freshness.
- **Hook in the first 1–2 seconds:** start at the peak moment, not the build-up.
- **Titles:** short, curiosity-driven, with the streamer's name, e.g. "Speed Didn't Expect This 😭". Add hashtags like `#kaicenat #shorts #streamer`.
- **Trend sources:** r/LivestreamFail, Twitch "Top Clips (24h)", Kick trending, X/Twitter streamer fan accounts.

**Posting schedule:** about 12pm, 4pm and 8pm EST (US audience). Keep the times consistent.

---

## 4. Automation Pipeline (build with Claude Code)

```
Find moments → Download → Cut → Transcribe/Caption → Brand/Edit → Review → Schedule
```

| Step | Free tool | Notes |
|---|---|---|
| Find trending clips | **Twitch API** (Get Clips, sorted by views), Reddit API (r/LivestreamFail) | Auto-pull the top clips from the last 24 h for your roster |
| Download | **yt-dlp** | Works on Twitch, Kick, YouTube VODs |
| Cut, crop to 9:16, add overlays | **FFmpeg** | Face-cam plus gameplay split layout, zooms |
| Transcription and captions | **faster-whisper / OpenAI Whisper** (local, free) | Word-level timestamps for animated captions |
| Remove dead air | **auto-editor** | Cuts silence automatically |
| Pick the best segment / write titles | **Claude Code** | Feed it the transcript to find the hook moment and generate titles and hashtags |
| Manual polish (optional) | **CapCut** (free) or **DaVinci Resolve** (free) | Use for the weekly compilation |
| Thumbnails | **Canva** (free) | Mainly for long-form |
| Schedule posts | **YouTube Studio scheduler** (free, built in) | Batch-schedule a day or a week at once |
| Cross-post | Meta Business Suite (free, schedules IG and FB), TikTok native scheduler | |
| SEO / analytics | **vidIQ** or **TubeBuddy** free tier, YouTube Studio Analytics | |

**About automated uploading:**
- The YouTube Data API can upload, but videos uploaded from an **unverified API project are locked to private** until Google audits the app.
- The upload quota (~1,600 units per upload out of a 10,000/day default) allows about 6 uploads a day, which is fine for you.
- **Recommendation:** automate everything up to a "ready" folder with title, description and tags in a text file. Then spend about 10 minutes a day reviewing and bulk-scheduling in YouTube Studio.
  - The human review step also protects you from the inauthentic-content policy and from posting something that breaks the rules.
  - Apply for the API audit later if you want full auto-posting.

---

## 5. 30-Day Execution Calendar
| Days | Focus |
|---|---|
| **0** | Channel and social setup, branding, join Whop campaigns |
| **1–3** | Build the pipeline with Claude Code. Post 2 clips/day, edited semi-manually, while the pipeline is unfinished. |
| **4–10** | 3 clips/day. Test different streamers, hook styles and caption styles. First weekly compilation. |
| **11–20** | Check analytics. Double down on the top 3 streamers and formats, drop the losers. |
| **21–30** | Scale what works. Keep posting consistently, never skip a day. Weekly compilation. Apply for YPP or Tier 1 as soon as you're eligible. |

**Daily routine (~30–45 min once automated):** check trending → run pipeline → review clips → schedule → reply to the top comments → cross-post.

---

## 6. Metrics to Track (weekly, in YouTube Studio)
- **Shorts:** "Viewed vs Swiped away" (aim for 70%+ viewed) and average % viewed (aim for 80–100%+ with loops)
- **Long-form:** CTR (aim for 5%+) and average view duration
- Subs gained per video, and which streamer or format is driving growth
- Keep a simple sheet: date, streamer, title, views at 24h and 7d, subs gained

---

## 7. Realistic Expectations and Money
- Hitting full YPP in 30 days is possible with one or two viral Shorts, but **not typical**. Treat the 30 days as finding out what works.
- **Fastest money, in order:**
  1. **Whop clipping campaigns:** paid per view, from day 1, on YouTube, TikTok and IG
  2. **YPP Tier 1** (500 subs): Super Thanks and memberships
  3. **Full YPP ad revenue.** Shorts RPM is low, about $0.03–$0.10 per 1,000 views. Long-form pays much more, which is why the weekly compilation matters.
  4. TikTok Creator Rewards (10k followers, videos 1 min+)

---

## 8. Don'ts (quick checklist)
- ❌ Raw re-uploads with no edits (YPP rejection)
- ❌ Clipping creators who forbid it, or full copyrighted music, movies or sports
- ❌ Buying subs or views, sub4sub, or misleading clickbait about real people
- ❌ Identical titles and templates on every clip (looks mass-produced)
- ❌ Skipping days. Consistency is the experiment.

---

## Verification / Next Step
Once approved, the first build task is the Claude Code pipeline:
1. A Python script that pulls the top Twitch clips for the roster.
2. It downloads them with yt-dlp, transcribes with faster-whisper, uses Claude to pick a hook and write a title, then renders a captioned 9:16 Short with FFmpeg.
3. It outputs each clip to `ready/` with a metadata file.

Test it by running it on 3 clips and checking the rendered videos by eye before the first scheduled post.

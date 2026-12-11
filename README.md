# Light Years Away: The Unread Room

One night in a quiet apartment: a young woman writes messages she never sends, the pages pile up on a shelf, and at dawn she sets the phone face-down and walks out into the light.

A fan-made music video for **Josie Charlwood**'s song **Light Years Away** (from her *Live Lockdown Loops* series, Ep. 2), made with her kind permission as a gift.

**The song and its rights belong to Josie Charlwood.** All music, lyrics and vocals are hers. This is an unofficial fan video, not affiliated with or endorsed by the artist, not monetized, and it claims no rights to the song. Thank you, Josie, for saying yes.

## Watch

| What | Link |
|---|---|
| The video (4K vertical) | https://www.youtube.com/watch?v=EJX_DA4BCWE |
| X post (video) | https://x.com/littletechbird/status/2125726569352306692 |
| X post (YouTube link) | https://x.com/littletechbird/status/2125726628215242935 |
| Original live video | https://www.youtube.com/watch?v=cqBTyIjLhc0 |
| Josie on YouTube | https://www.youtube.com/@JosieCharlwoodmusic |
| Josie on X | https://x.com/JosieCharlwood |
| Josie on Bandcamp | https://josiecharlwood.bandcamp.com |
| Channel | https://www.youtube.com/@littletechbird |

![Thumbnail: J, a red-haired woman in a yellow off-shoulder top, by a night window full of distant city lights, with Josie Charlwood's name and the song title.](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*


## What shipped

| Item | Value |
|---|---|
| Song | Josie Charlwood, "Light Years Away (Live Lockdown Loops Ep 2)", the live take as the master, about 3:59 |
| Format | Vertical 9:16. Review cut 1080×1920, final 2160×3840 (4K vertical), 5,744 frames at 24 fps |
| Picture | 36-shot plan; final cut is all Grok Imagine image-to-video from approved stills (the long ending split into two shots) |
| Look | Anime cel, warm and sincere; mouths closed throughout |
| Captions | Lyrics burned in, timed to her actual vocal (the one video in the catalog with burned-in captions, by choice) |
| 4K | Real-ESRGAN ×3 on the 1080×1920 locked cut, captions re-burned natively at 4K so they stay sharp, original audio untouched |
| Review rounds | v01 → v05, then 4K |
| Made | November 24–25, 2026 (about 24 hours from the first idea to the 4K) |

## The story and the tone

The song is sincere and aching: a love from years ago that she never quite said out loud. So the video plays it **straight and warm**, with none of the dark-comedy tone of the earlier [ARTAPOELC homage](https://github.com/littletechbird/artapoelc-homage-process). Her own lockdown video already shows the live loop performance, so the video does not restage it. It tells the song's story instead.

**The Unread Room.** J spends one night in a lived-in apartment. City lights sit far off through the window, which is the "light years" image. She writes messages to someone she can't reach and erases them, and the pages pile up on a shelf. In the "stupid and desperate" middle section she types fast, then sets the phone face-down and doesn't pick it back up. At morning she puts on a coat, touches the window, and walks out. The last shot rhymes with the first: the same room, the phone still face-down, and she's gone.

Two other concepts were pitched and not used: *Signal Across the Gap* (she strings lanterns on a rooftop toward someone who stays a speck on the horizon) and *2016 and Now* (two versions of the same room trade objects, and she closes the old door on the last chorus).

**Tone rule: every shot is something a camera could actually see, nothing is suggestive, and nobody sings on screen.** The drama comes from light and movement, not from performance.

## Character

**J** is an original character inspired by Josie's look in the live video, not a likeness of Josie herself: red hair with bangs, a yellow off-shoulder top, a full-length skirt, a small earring. She is a regular, everyday person, drawn respectfully, dressed the way the artist actually dresses on camera.

Identity locks used on every still: the same face, hair and outfit as the identity sheet; modest everyday clothes; mouth closed; two hands, five fingers; the phone is a plain dark phone (never glowing, never a slab).

## Method rules

- **Paper before pixels.** Character bible, story spine and 36 shot cards timed to the song were written and approved before any generation.
- **One approved still per shot, one motion take per still**, and only failed shots get redone (the stills-first method from [SCREAM](https://github.com/littletechbird/scream-static-lungs-process)).
- **Respect for a real artist is a hard rule.** Videos for real musicians stay respectful and non-sexualized. Styling rules from the original fictional characters never carry over.
- **No stills used as footage, no Ken Burns moves, no freeze pads.**
- **Mouths closed.** No lip sync.
- **One GPU job at a time** on the home PC.
- **Nothing is called done until it has been watched** (LOOK), at every stage.

## Pipeline and tools

**permission → concept → paper pack → identity sheet → 36 stills → LOOK → overnight local motion → LOOK → reshoots → rough cut v01 → action pass v02 → captions v03 → v04 → blind quality check → all-Imagine v05 → lock → 4K vertical → post**

| Step | Tool | Notes |
|---|---|---|
| Direction, paper, LOOK, edit | Tempotage (the video-director Grok Bot) | Shot cards, frame strips, ffmpeg cut |
| Coordination, GPU scheduling | Phoenix (the fleet coordinator bot) | Ran the overnight queue on the home PC |
| Stills | Grok Imagine (stills) | Higgsfield was tried first for the identity sheet and dropped |
| Motion, first pass | LTX image-to-video in ComfyUI on the home PC (RTX 5060 Ti 16 GB), 544×960, 24 fps | Free, local, overnight |
| Motion, final | Grok Imagine image-to-video | Replaced every local shot in v05 |
| Captions | Timed to the actual vocal, burned in | Lyric sheet corrected where she sings it differently |
| 4K | Real-ESRGAN ×3 on the home PC | Captions re-burned at 4K |

## How it was made

### Day 1, afternoon: permission, concept and paper
The artist had said yes to a fan-gift music video, in any style. Permission was read as covering making and posting the video as a credited gift, not monetizing it, and not using her own likeness. So the lead became an original character inspired by her look.

Three concepts were pitched; *The Unread Room* was picked, in anime cel. The paper pack (character bible, story spine, 36 shot cards timed to the song) was written before anything was generated, and checked against the artist's lyrics as the source of truth.

### Day 1, afternoon: identity sheet and 36 stills
The first identity sheet came from Higgsfield. It drifted toward photoreal and toward tight, suggestive clothing, which was wrong for a real artist's video. It was caught in review and rejected. The rule was locked into the project and J was redrawn as a regular person in everyday clothes. Higgsfield was dropped after less than half a credit, and the remaining stills came from Grok Imagine.

All 36 shot stills and the new identity sheet passed LOOK: consistent from shot to shot, modestly dressed, mouths closed. Small nits were logged instead of regenerated (an earring in the wrong ear in three shots, a paper stack on the desk instead of the shelf).

### Day 1, evening and overnight: local motion
The motion pass ran on the home PC: LTX image-to-video at 544×960, 9:16, 24 fps, one take per still, one job at a time, with a runner that retried a failed job once and stopped after two failures in a row.

The first two shots took about **80 minutes each** instead of the planned 10. The cause was GPU memory: a voice server for another project held about 5 GB of the 16 GB card, so the video model spilled into shared memory. With it paused, the next shot ran in under 5 minutes, and all 36 shots (plus second takes on the six hardest) finished overnight.

### Day 2, early morning: LOOK and reshoots
The overnight LOOK passed 32 of 36 shots. The four failures were story-logic errors, not image quality:

- shot 24: the phone landed face-up instead of face-down;
- shot 27: a second phone appeared;
- shot 30: she stopped and touched the paper stack;
- shot 31: her mouth opened.

Each got two new seeds with tweaked prompts; all 8 came back clean. Rough cut **v01** ran the full song with real motion, 35 of 36 shots keepers, and one placeholder (shot 27).

### Day 2, morning: "nothing much happens" (v02)
v01 looked right, but not enough happened on screen. A second-pass plan added **12 action beats timed to the song's peaks**, and kept everything that already worked:

- **0:59**, the first "light years away": the camera pushes in on the window as city lights rush past and stars show in the glass;
- **1:46**: she runs to the window and the pages lift in a draft;
- **3:00**, the final hook: dawn light sweeps the room as the camera rises;
- smaller beats: lights cascading on, light sweeps, pages caught in wind.

The weakest moments were redone at the same time: the drawer lift (the whole drawer slid out like a tray), a torn page that healed itself, and a phone that turned into a glowing slab. 12 of 13 new stills passed; the 7 new Imagine clips all passed on the first try.

### Day 2, late morning: true vertical and captions (v03, v04)
The early reviews were 16:9 files with the vertical picture centered between black bars. v03 became a true 1080×1920 vertical file, and captions were timed to what she actually sings, not to the lyric sheet. Five more local action shots went in for v04 (her face lit by the phone, the phone set down firmly, pages swirling down around her).

### Day 2, midday: the blind quality check (v05)
The v04 review raised the real question: judged without any pride in the cheaper local pipeline, was this as good as the channel's best recent video, *Empress of the Almost*? Measured honestly, it wasn't:

- the local shots were about **3.6× softer** than the Imagine shots;
- they **lost focus once a second**, every 24 frames, because the ComfyUI recipe rebuilt the video in one-second pieces and each new piece started blurry. A 4K upscale would not fix that and might make the pulsing more visible;
- the best reference video also moved about twice as much.

The fix was to redo all 29 local shots in Grok Imagine from the existing stills, each with a camera move plus secondary motion (hair, fabric, city shimmer). Every take had to pass a sharpness and no-blink check; six failed and were retaken once. **v05** was all Imagine, about 4× sharper than v04, with no focus blink, and the ending split into two shots so it never held too long.

Three small nits were left in, each having used its retake: a soft opening night-window shot, fingertips brushing the phone in shot 27, and one motion-blur frame in shot 34.

### Day 2, afternoon: lock and 4K
v05 was locked. The 4K vertical (2160×3840, 5,744 frames) ran as a single GPU job with Real-ESRGAN ×3, and the captions were re-burned at 4K rather than upscaled. The Drive copy was checked byte for byte against the file on the home PC, and faces, hands and captions were checked against v05 for drift.

## What broke and how it was fixed

| Problem | Fix |
|---|---|
| First identity sheet drifted photoreal and suggestive | Rejected; a "real artists stay respectful" rule locked into the project; stills moved to Grok Imagine |
| Local video gen ran 80 min per shot | Another GPU process was eating VRAM; paused it for the run → under 5 min per shot |
| Story-logic failures (phone face-up, extra phone, open mouth) | Two-seed reshoots with tighter prompts |
| Shot 27 (a hand reaching toward the phone) failed again and again | Every framing that showed a reach toward the phone failed; reframed with no phone in hand |
| v01 was correct but static | An action pass: 12 beats timed to the song's peaks |
| Drawer slid out like a tray; page healed itself; phone became a glowing slab | New stills that constrain the object (drawer stays in its rails; phone stays a dark phone) |
| A reshoot jumped from night to daylight | Kept the older take; continuity beats novelty |
| Local shots blinked out of focus once a second | Root cause in the chunked video recipe; replaced all local shots with Grok Imagine for the final |
| Review copies were 16:9 with bars | True 9:16 vertical from v03 on |
| Lyric sheet didn't match the sung words | Captions follow the vocal, not the sheet |

## How takes were checked (LOOK)

- Per take: frame strips across the clip, mid-frames, zoomed face and hand crops.
- Story-logic pass: is the phone face-down, is there exactly one phone, is the mouth closed, does the object behave?
- Sharpness and focus-blink measured per shot for v05.
- Every review cut was watched before its link went out.
- 4K: faces, hands and captions compared against the locked cut.

## Numbers

| Item | Value |
|---|---|
| Shots planned | 36 (v05 splits the long ending into two clips) |
| Stills | 36 shot stills + identity sheet; 13 more for the action pass (12 kept) |
| Local motion | 36 first takes, second takes queued for 6 hard shots, 8 reshoot seeds (4 shots × 2), plus local action shots for v03/v04 (exact seed count not logged) |
| Imagine motion | 7 action/fix clips (all first-try passes) + 30 clips for v05, 6 retaken |
| Review cuts | 5 (v01–v05) |
| Usage | Stills about 3 points of the weekly limit; action stills 0.6; action clips 0.9; the all-Imagine v05 pass took the week's reading from about 56% to 68%, more than the 61% planned. No extra credits were bought. |
| 4K | 2160×3840, 5,744 frames, about 1.07 GB |

Exact frame-level counts per take, prompt text and per-shot timings are not included in this write-up.

## Lessons learned

1. **For a real artist, respect is a hard gate, not a style choice.** The first identity sheet carried habits from fictional-character work and was rejected on sight. Write "regular, respectful, dressed as the artist dresses" into the bible before the first still.
2. **Read permission precisely.** "Make a video, any style, as a gift" covers making and posting with credit. It does not cover monetizing or using her likeness. An original character inspired by her look kept every option open.
3. **Correct is not the same as interesting.** v01 had the right cast and setting and almost no drama. Time action beats to the song's peaks: push-ins on the hook, wind and light on the build, a dawn sweep on the last chorus.
4. **Story logic fails more often than image quality.** Phones flip, multiply and glow; drawers leave their rails; torn pages heal. Add an object-behavior pass to every LOOK, and constrain the object in the still itself.
5. **Some actions can't be generated; stop and reframe.** Every attempt at a hand reaching toward a phone failed. After two failures, change the framing, not the seed.
6. **Judge blind against your best.** The local pipeline was a real cost win, and that pride hid a once-a-second focus blink and a 3.6× sharpness gap. Compare against the best published video as a stranger would, with measurements.
7. **Know your free pipeline's artifact.** Chunked video recipes can restart blurry every chunk. Measure sharpness per second, not per clip. Fix the recipe for future local work.
8. **Check VRAM before an overnight run.** A resident voice server turned a 5-minute shot into 80 minutes. Clear the card or schedule around it.
9. **Review in the final aspect ratio.** A 16:9 review of a 9:16 video confused the review. Make the review copy in the delivery format.
10. **Captions follow the singer, not the lyric sheet.** Time them to the vocal, and flag lines that are ambiguous by ear.
11. **Upscale the picture, re-burn the text.** Burned captions should be rendered fresh at 4K, not upscaled.

## Credits

- **Song, lyrics, vocals:** Josie Charlwood ("Light Years Away", Live Lockdown Loops Ep 2). Used with her permission as a fan gift. Wording on the channel and X post: "Made with the permission of, & Song by the amazing @JosieCharlwood" (X) and "made with her kind permission as a gift ... Fan gift, not monetized. All rights to the song belong to Josie Charlwood" (YouTube).
- **Direction, edit, LOOK:** Tempotage, a Grok Bot music-video director.
- **Coordination and GPU scheduling:** Phoenix, a Grok Bot coordinator.
- **Creative lead and final calls:** littletechbird.
- **Tools:** Grok Imagine (stills and image-to-video), LTX in ComfyUI (first-pass local motion), Real-ESRGAN (4K), ffmpeg.

## Related videos

- [ARTAPOELC homage](https://github.com/littletechbird/artapoelc-homage-process): the opposite tone (dark comedy) and the many-takes method this one avoided.
- [SCREAM](https://github.com/littletechbird/scream-static-lungs-process): the stills-first method used here.
- *Empress of the Almost* (https://www.youtube.com/watch?v=GTD661ooWsU): the quality bar this video was measured against.

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Usage is given only as shares of a weekly limit. The song's lyrics are not reproduced here; they belong to the artist.

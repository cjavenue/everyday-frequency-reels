# A Day in the Life of a Caveman (Mid-century Cartoon) — delivery

**Title:** What did a Stone Age day actually look like?
**Length:** 64.5 s (12 storyboard scenes × 5 s + a 4.5 s end card) · 1080×1920 · 30 fps · H.264 + AAC 48 kHz
**File size:** 224.2 MB from the render → 94.3 MB after a two-pass H.264 re-encode at 11.5 Mbps (same size, frame rate and audio)
**Cover frame:** 53.5 s ("MISSION ACCOMPLISHED" with the four ticked jobs), `videoCoverMilliseconds: 53500`

## Assumptions made
- **Style:** /lemo-opuscar/Mid-century Cartoon, as chosen. Flat off-register colour cels, broken ink line, held bodies with moving hands, paper grain. Palette from your storyboard: sandstone #D7B98C and earth #98704E as hero colours (cave, hide), moss #4A4937 for the forest, fire amber #D8A64D and terracotta #B65F36 as accents, charcoal #242A26 ink.
- **Story:** your 12 scenes, 5 s each, in order. The style's how-to grammar adds stamped job medallions (1 food, 2 water, 3 wood, 4 fire) that tick off as a checklist at dinner.
- **Transitions:** every scene change is a 0.8 s eased dissolve (the style's irises and wipes are not used).
- **End card:** title and key message only ("Food, water, wood and fire. Every single day."), 4.5 s, no handles. This takes the film to 64.5 s, within the 60–90 s range.
- **Narration:** the same humanizer-edited lines as the gouache version, with three more edits: S3 "No fridge, no kitchen, not even a coffee machine.", S6 "He can't last long without clean water.", S11 "Nothing fancy, but today he found what he needed."
- **Captions:** separate .srt only (16 one-line cues, longest 44 characters, each held ≥ 1.8 s). Not burned in.
- **Posting:** you chose to replace the 24 Dec gouache post with this version. The gouache folder stays in the repo untouched.

## Voice
bm_fable (British male), the warmest storyteller read and the clearest on the speech check.
Speech check: Whisper's model host (huggingface.co) is blocked here, so PocketSphinx (offline, US-English model) scored each voice on the same phoneme script. It misreads British vowels, so the scores only rank the voices against each other.

| Voice | Word accuracy |
|---|---|
| **bm_fable** | **0.862** (chosen) |
| bf_emma | 0.773 |
| bm_george | 0.770 |
| bf_isabella | 0.703 |

**Phonemes fixed by hand:** last /lˈɑːst/ (espeak gave /last/), branches /bɹˈɑːntʃɪz/ (gave /bɹantʃɪz/). All 12 lines reviewed in IPA: "a" is /ɐ/; neighbourhood /nˈeɪbəhˌʊd/; survive /səvˈaɪv/; supermarkets /sˈuːpəmˌɑːkɪts/; tonight /tənˈaɪt/.

## Audio review
- **Pace:** 0.92× base. Six lines ran fast and were regenerated slower: l03 (0.80×), l04 (0.77×), l06 (0.81×), l10 (0.80×), l11 (0.77×), l12 (0.68×). Lines now run 130–150 wpm; l01 is 130 on purpose for the opening.
- **Turning point:** 2.4 s with no voice (28.6–31.0 s), music and ambience gated to near silence (28.95–31.0 s) before the deer.
- **Sync:** each line starts 0.35–0.8 s into its scene and ends before the next dissolve begins; none is cut.
- **Mix:** voice 9.3 dB above the music during speech; music rises ~5 dB between lines. Score: original cool-jazz combo (vibes, flute, jazz bass, brushes, bongos), light vibes for the morning, walking bass in the forest, low tremolo after the hush, bongos on the way home, flute theme back by the fire, then a fade. Each job stamp has its own vibes chord and a damped rubber-stamp sound.
- **Foley:** leaves, berry plucks, pouch, footsteps on earth, splash/drip/sip, twig snaps, hooves, fire crackle and ignition, crickets at night.
- **Loudness on the final MP4:** −14.0 LUFS integrated, true peak −1.3 dBTP (after AAC).

## Worth a listen
The recogniser misheard these on the clean voice track. They are probably fine, but please listen:
- 0:00 "Long before cities, **clocks and** supermarkets" (heard "clocks in")
- 0:15 "Everything he needs is **out there** somewhere" (heard "I'll bet")
- 0:20 "The forest is **his supermarket**" (heard "he's super market")
- 0:25 "He **can't** last long" (British /kɑːnt/; heard "caught")
- 0:35 "**Dry** branches now mean a fire tonight"
- 0:45 "keeps the **dark** outside" (heard "dog")
A PocketSphinx pass on the final mix scored low (0.27) because the US model struggles with music underneath; it is not a reliable check on this mix.

## Quality checks
- 1,935 frames rendered, no blank or black frames (blackdetect found none).
- Full bleed: every set is painted far larger than the frame at its widest camera position.
- Titles, medallions and the main subject sit in the focus area (x 162–918, y 288–1536); the reading-time check passed for all 13 on-screen texts.
- Sample contact sheet and three full-size frames were sent before the full render; a second contact sheet from the final file was checked by eye.

## Post texts
**Title (44 chars):** What did a Stone Age day actually look like?

**TikTok caption:**
No fridge, no clock, no coffee 🔥 One imagined Stone Age day: berries for breakfast, water from the stream and a fire before dark.
#stoneage #prehistory #history #caveman #learnontiktok #explained

**Facebook description:**
Long before cities, clocks and supermarkets, every day came down to food, water, wood and fire. Follow one imagined Stone Age forager from first light to firelight, told like a 1950s classroom cartoon.

"Caveman" is an old nickname, not a scientific term. Stone Age people did use caves and rock shelters, but mostly for part of the time; many camps were in the open near food and water, and people lived in groups rather than alone.

Routines varied hugely by place and over hundreds of thousands of years, so this is one possible day, not everyone's.
Sources: English Heritage (2014) · Nautilus, interview with archaeologist Margaret Conkey (2014) · Am J Clin Nutr 118(3), 2023 · Berna et al., PNAS 2012

**SEO keywords:** stone age daily life · a day in the life of a caveman · prehistoric life explained · hunter-gatherer daily routine · did cavemen live in caves · palaeolithic life · what did cavemen eat · early humans and fire · stone age shelter · foraging for food · prehistoric cartoon · 1950s style animation · history explained short · how early humans survived

**Pinned comment:**
Sources: English Heritage, "Did cavemen actually live in caves?" (2014) · Nautilus, "The caveman's home was not a cave" (2014) · Am J Clin Nutr 118(3):549–560 (2023), forager diets · Berna et al., PNAS 2012, fire at Wonderwerk Cave about 1 million years ago. This is one imagined day; real routines varied by place and period.

## Schedule
- **Slot:** Thursday 24 December 2026, 10:00 Sri Lanka time, TikTok + Facebook Reel together, auto-publish on, AI content declared. This version replaced the gouache video in the existing 24 Dec post (same caption and title, new video, cover frame 53.5 s). No extra Metricool post used: December stays at 18 of 20.
- **Next free slot:** Monday 28 December 2026, 10:00 (the last 2 of December's 20).
- **Metricool:** https://app.metricool.com/planner/calendar?blogId=8314858&openWithPostUuid=-8830255606377332376
- **App approval cards:** none appeared.

## Update 23 Dec 2026: cancelled
At CJ's request this reel will not post. The 24 Dec post is now a draft with auto-publish off (Metricool post 482588101), so nothing goes out. The 24 Dec 10:00 slot is free for the next reel. The video files stay in this folder.

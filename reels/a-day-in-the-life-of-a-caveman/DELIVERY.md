# A Day in the Life of a Caveman — delivery

**Title:** What did a Stone Age day actually look like?
**Length:** 60.0 s · 1080×1920 · 30 fps · H.264 + AAC 48 kHz · 44.5 MB (no re-encode needed)
**Cover frame:** 13.5 s ("BREAKFAST?"), `videoCoverMilliseconds: 13500`

## Assumptions made
- **Style:** /anidoodle/Mid-century gouache, as chosen, with your storyboard palette: sandstone #D7B98C and earth brown #98704E as the hero colours, fire amber #D8A64D and terracotta #B65F36 as accents, charcoal #242A26 for text. Morning scenes are warm, the forest muted green, the evening amber.
- **Story:** your 12 scenes, 5 s each, in order. Every scene change is a 0.8 s eased dissolve (none of the style's own transitions).
- **Narration:** your lines, with five light edits from the humanizer pass: S2 "one simple job: survive", S6 "Clean running water. He can't last long without it.", S8 "Dry branches now mean a fire tonight.", S10 "The fire keeps him warm, and keeps the dark outside.", S12 "Tomorrow, he'll do it all again."
- **On-screen text:** your overlays, unchanged. "6:00 AM" is kept as the joke after "before clocks". Titles are charcoal on the light scenes and cream on the dark ones, so both read on a phone.
- **Captions:** a separate .srt only (21 one-line cues, longest 37 characters). Not burned in, per the current project rule.
- **Characters:** one caveman model in every scene: stocky, messy dark hair, full beard, one-shoulder hide, rope belt, leaf pouch, bare feet. Scene 4 shows him from behind, walking out of the shelter into the light.
- **Accuracy:** the description and pinned comment say that "caveman" is a nickname, that most Stone Age camps were in the open with caves used seasonally, and that people lived in groups. The film shows one imagined day.
- **End card:** title and key message only ("Food, water, shelter, warmth. Every single day."). No handles.
- **Motion critique fixes:** text lands 0.5 s after each dissolve with a 28 px rise, actions start after the camera settles, the stand-up and crouch have a small anticipation, and there is a 2 s hush before scene 7.

## Voice
bm_fable (British male). It scored best on the speech check, and its warm storyteller read suits a gentle, slightly funny story.
Four British voices were generated from the same phoneme script at 0.92×. Whisper's model host is blocked here, so the check used PocketSphinx (offline, US-English model). It misreads British vowels, so the scores only compare the voices with each other.

| Voice | Word accuracy |
|---|---|
| **bm_fable** | **0.892** (chosen) |
| bm_george | 0.790 |
| bf_emma | 0.739 |
| bf_isabella | 0.663 |

**Phonemes fixed by hand:** last /lˈɑːst/ (was /last/), branches /bɹˈɑːntʃɪz/ (was /bɹantʃɪz/). All 12 lines were reviewed in IPA: "a" is /ɐ/, not "ay"; neighbourhood /nˈeɪbəhˌʊd/; survive /səvˈaɪv/; supermarkets /sˈuːpəmˌɑːkɪts/.

## Audio review
- **Pace:** 0.92× base. Lines 9 and 10 were regenerated slower (0.84×, 0.85×) because they ran at 173 and 167 wpm. Lines 2–11 are now 118–160 wpm. Line 1 is 106 wpm, slow on purpose for the opening.
- **Turning point:** about 3 s with no voice (29.1–32.1 s) and near-silent music before scene 7.
- **Sync:** every line starts 0.5–0.6 s into its scene and ends before the next dissolve. No line is cut by a dissolve.
- **Mix:** voice 9.5 dB above the music and effects during speech. The music follows the story: light wood and marimba for the morning, playful plucks and hand drums in the forest, a low drone at the deer, deeper drums on the way home, then the flute theme returns by the fire and fades.
- **Loudness on the final MP4:** −14.0 LUFS integrated, true peak −1.6 dBTP (after AAC).

## Worth a listen
The recogniser misheard these. They are probably fine, but please listen:
- 0:00 "Long before cities, **clocks and** supermarkets" (heard "clocks in")
- 0:11 "No **fridge**" (heard "French")
- 0:16 "Everything he needs is **out there** somewhere" (heard "our best")
- 0:21 "The forest is **his** supermarket"
- 0:26 "He **can't** last long without it" (British /kɑːnt/; heard "caught")
- 0:56 "Tomorrow, **he'll** do it all again"

## Quality checks
- All 1,800 frames rendered. No blank or black frames (darkest frame average Y 53, at the final dim).
- Full bleed: every set is painted larger than the frame at its widest camera position. The edge scan found no bare canvas. The only near-black edge pixels are ink lines in the scene 4 cave walls.
- Titles and the main subject start inside the focus area (x 162–918, y 288–1536).
- The sample contact sheet and three full-size frames were sent before the full render.

## Post texts
**Title (44 chars):** What did a Stone Age day actually look like?

**TikTok caption:**
No fridge, no clock, no coffee 🔥 One imagined Stone Age day: berries for breakfast, water from the stream and a fire before dark.
#stoneage #prehistory #history #caveman #learnontiktok #explained

**Facebook description:**
Long before cities, clocks and supermarkets, every day came down to food, water, shelter and warmth. Follow one imagined Stone Age forager from first light to firelight.

"Caveman" is a nickname, not a scientific term. Stone Age people did shelter, cook and paint in caves and rock shelters, but mostly for part of the year. Most of their camps were in the open near food and water, and they lived in groups rather than alone.

Routines varied hugely by place and over hundreds of thousands of years, so this is one possible day, not everyone's.
Sources: English Heritage (2014) · Nautilus, interview with archaeologist Margaret Conkey (2014) · American Journal of Clinical Nutrition 118(3), 2023 · Berna et al., PNAS 2012

**SEO keywords:** stone age daily life · a day in the life of a caveman · prehistoric life explained · hunter-gatherer daily routine · did cavemen live in caves · palaeolithic life · what did cavemen eat · early humans and fire · stone age shelter · rock shelter prehistory · foraging for food · prehistoric animation · history explained short · how early humans survived

**Pinned comment:**
Sources: English Heritage, "Did cavemen actually live in caves?" (2014) · Nautilus, "The caveman's home was not a cave" (2014) · Am J Clin Nutr 118(3):549–560 (2023), forager diets · Berna et al., PNAS 2012, fire at Wonderwerk Cave. This is one imagined day; real routines varied by place and period.

## Schedule
- **Slot:** Thursday 24 December 2026, 10:00 Sri Lanka time, TikTok + Facebook Reel together, auto-publish on, AI content declared. This is 2 working days after the 22 Dec reel. It is the 9th reel in December (18 of 20 network posts).
- **Next free slot:** Monday 28 December 2026, 10:00 (20 of 20 for December).
- **Metricool:** https://app.metricool.com/planner/calendar?blogId=8314858&openWithPostUuid=-8830255606377332376
- **App approval cards:** none appeared.

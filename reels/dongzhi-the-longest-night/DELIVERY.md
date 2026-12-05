# Dongzhi: the longest night — delivery pack

**Film:** dongzhi-the-longest-night.mp4 · 1080×1920 · 30 fps · H.264/AAC · 94.2 s · 49.1 MB · −14.0 LUFS (true peak −1.7 dBFS)
**Captions:** dongzhi-the-longest-night.en-GB.srt (37 one-line cues; not burned in, per the project rules). Key words appear in the picture as paper strips.
**Cover:** dongzhi-the-longest-night-cover.jpg, the end card at 1:33.0 (videoCoverMilliseconds 93000)

## Title (49 characters)
Why China feasts on the longest night of the year

## TikTok caption
The darkest night of the year is a feast in China 🌙 Tangyuan, ear-shaped dumplings and an 81-petal plum blossom that counts down to spring.
#dongzhi #wintersolstice #chineseculture #tangyuan #learnontiktok #explained

## Facebook description
On the longest night of the year, families across China sit down to a feast. The festival is Dongzhi, "winter's extreme", and this year it falls on 22 December in China, when Beijing gets about 9 hours 20 minutes of daylight. In old yin–yang thought it is the peak of yin, the cold and the dark, and the moment yang, the light, starts to come back. The Han dynasty made it an official festival more than 2,000 years ago.

In the south people eat tangyuan, sticky rice balls in sweet soup, round for a family that is together again. In the north it is dumplings: legend says the Han physician Zhang Zhongjing shaped them like ears to treat frostbite. Korea marks the day with red bean porridge to keep bad spirits away, and in Japan people take a hot yuzu bath.

Then the counting begins: winter is split into nine nines, 81 days. Some families draw a plum blossom with 81 petals and colour one in each day. When the last petal is red, spring is close.

Sources: Royal Museums Greenwich; TravelChinaGuide and China Highlights (2026 date); Wikipedia (Dongzhi Festival; December solstice); China Daily; Sixth Tone; Korea.net (National Folk Museum of Korea); Nippon.com; UNESCO Intangible Cultural Heritage (24 Solar Terms, 2016).

## SEO keywords
Dongzhi festival · Chinese winter solstice festival · Dongzhi 2026 date · longest night of the year China · tangyuan meaning · why eat dumplings on winter solstice · Zhang Zhongjing dumplings legend · yin and yang winter solstice · counting the nines shujiu · 81 day plum blossom chart · xiaohan tu · Korean patjuk winter solstice · Japanese yuzu bath toji · 24 solar terms explained · winter solstice traditions Asia

## Pinned comment
Sources 🌙 RMG & TravelChinaGuide (solstice; 22 Dec 2026 in China) · Wikipedia "December solstice" & WeatherSpark (Beijing 9 h 20 min) · Wikipedia "Dongzhi Festival" (yin–yang, Han dynasty, tangyuan) · China Daily & Visit Beijing (Zhang Zhongjing legend) · Sixth Tone & China Daily (nine nines, 81-petal plum chart) · Korea.net (patjuk) · Nippon.com (yuzu bath) · UNESCO ICH 2016 (24 Solar Terms).

## Assumptions made
- **Style:** Paper-cut Lightbox (/lemo-opuscar/Paper Lantern), as chosen, always full bleed. No references or palette were supplied, so the palette is the style's own winter-night ladder (#0a1330 → #6a86c2 → #3f5a92 → #222c5a → #0e1532), lamp amber #ffb862 as the hero light and seal red #b02e22 as the single accent (the seals, the red bean porridge and the 81 plum petals). Each place changes ladder: pale winter day for the short sun, violet for the Han hall, warm wood for tangyuan, cream lamplight for the plum chart, dawn peach for the ending.
- **Story:** one town in paper through one night. Why (the shortest day, yin at its peak, the light turning) → What (families, tangyuan, dumplings, Korea and Japan) → the lamp dims for a 2.0 s near-silence → How (counting nine nines on a plum chart, petals filling faster and faster) → dawn.
- **Length: 94.2 s.** Slightly over the 90 s target, under the 100 s cap: the turning-point silence and the 81-petal countdown need room. I trimmed two lines to get here (the Zhou-dynasty mention and the yuzu "colds" reason).
- **Folklore told as folklore:** "Legend says" for Zhang Zhongjing; the plum chart is "some families". The 2026 date is given as 22 December in China (the solstice is 21 Dec 20:50 UTC, which is 22 Dec Beijing time).
- **Rendering:** my own Python paper-lightbox compositor in place of the style's three.js engine (no GPU here), keeping the style's rules: one flat colour per sheet, backlight through paper, rim light and cast shadows, emissive windows with bloom, paper-strip text growing from its edge.
- **Transitions:** every scene change is a 0.8 s eased cross-dissolve with both scenes drawn underneath. No black frames (blackdetect: 0). No voice line crosses a dissolve.
- **Motion critique** (applied before the build): strips grow from the left with a small settle, 0.5 s, staggered; windows light in a seeded random order 120 ms apart with a flicker overshoot; the yin–yang scene is split into three beats; the plum petals accelerate and the last one overshoots to 1.12 and settles.
- **Humanizer:** narration and captions rewritten to drop the closing aphorism ("where the light turns back" became "From tonight, the days grow longer") and a forced triad.

## Voice
**bm_george** (British male, Kokoro): a warm storyteller's read for a festival story, and the clearest voice in the speech check.

| Voice | Word accuracy (same script, 0.92×) | Median pace |
|---|---|---|
| **bm_george** | **0.807** (chosen) | 153 wpm |
| bm_fable | 0.751 | 162 wpm |
| bf_emma | 0.707 | 186 wpm, too fast |
| bf_isabella | 0.707 | 181 wpm |

Final track (per-line speed 0.76–1.17×): 78.2% word match on everyday words (names excluded), with an offline US-English recogniser (PocketSphinx). Whisper's model host is blocked here, and most misses are the recogniser's ("dark" heard as "dog", "petals" as "pencils").

## Audio review
- **Pronunciation set as IPA (no respellings):** Dongzhi /dˌʊŋdʒˈɜː/ · tangyuan /tˌɑːŋjuˈɛn/ · Zhang Zhongjing /dʒˈɑːŋ dʒˌʊŋdʒˈɪŋ/ · Han /hˈɑːn/ · Beijing /bˌeɪdʒˈɪŋ/ · yuzu /jˈuːzuː/ · yin /jˈɪn/ · yang /jˈaŋ/. The recogniser heard the j-sounds of "Zhang Zhongjing" and "Dongzhi" as "joan… jing" and "don't joke", which matches the intended /dʒ/ rather than espeak's default /ʒ/.
- **Pace:** 140–152 wpm per line (median 146). 0.6 s between lines within a scene; about 2.0 s of near-silence (24 dB under the film's average) before "Then the counting begins."
- **Sync:** all 15 lines land inside their scene, clear of every dissolve. Strips appear on the spoken word.
- **Mix:** voice 9.4 dB above the music during speech, music ducked under the voice. Low end (20–120 Hz) 5.0 dB under the mids. No clipping.
- **Loudness on the final MP4 (after AAC):** −14.0 LUFS integrated, true peak −1.7 dBFS.

## Music and sound
An original score made in code: CC0 samples (VS Chamber Orchestra CE, VCSL, Karoryfer) plus modelled guqin and pipa, in D pentatonic.
- Setup: glockenspiel music-box notes and a guqin harmonic as the moon opens; guqin and harp for the title; harp ostinato and flute for the short day.
- Darker for yin (low cellos and violas on B and G, a bending guqin), then a rising glockenspiel and violins as yang returns; erhu over zither for the Han dynasty.
- One chime per window as the town lights up; a warm flute tune with zither and pipa tremolo for the food.
- Turn: everything drops away as the lamp dims; the first sound back is a guqin harmonic with hand chimes.
- One soft glockenspiel note per petal, climbing; tubular bell on the last red petal; the flute theme comes back at dawn and ends on D major.

Foley is synthesised: paper slides and card taps for strips, switch clicks and shimmer for lights, footsteps in snow, tangyuan plops, cauldron bubbles and fire crackle, water, brush dabs per petal, a snow-wind bed, soft swells (never a whoosh) for dissolves.

## Worth a listen
- 0:09 "**Dongzhi**" and 1:28 "**Dongzhi**"
- 0:44 "**tangyuan**"
- 0:55 "Zhang **Zhongjing**"
- 1:01 "red bean porridge", where the recogniser was least sure
- 1:19 "eighty-one **petals**"

## File size
49.1 MB, under 100 MB, so no re-encode was needed.

## Approval cards
None appeared.

## Posting
- Scheduled: **Tue 22 Dec 2026, 10:00 Sri Lanka time**, which is Dongzhi itself in China. TikTok and the Facebook page together (Reel, AI content declared, auto-publish on, cover frame 93.0 s). Metricool post 455543375.
- Next free slot: Thu 24 Dec 2026, 10:00.
- GitHub: https://github.com/cjavenue/everyday-frequency-reels/tree/main/reels/dongzhi-the-longest-night
- Metricool planner: https://app.metricool.com/planner/calendar?blogId=8314858&openWithPostUuid=-9086846331776972311

# AFTERLIGHT voice casting auditions

Model: Eleven v4 (newest, audio tags supported). Stability 50% (default, medium), Similarity 75%, MP3 44.1kHz 128kbps.
Each click on Generate made 2 variants; only variant "Generation 1" was downloaded. Lines pasted exactly as given.
Credits: 6,286 before, about 1,733 after.
Notes: the notes column comes from ElevenLabs voice descriptions, NOT from listening (audio not auditioned by the agent). voice_ids are the standard ElevenLabs stock-library IDs recalled from memory, not read from the UI: verify before relying on them. Kagari speed 0.95: no speed control exists in the v4 TTS panel, so not applied.

| Role | n | Voice | voice_id | Note (listing description) | File |
|---|---|---|---|---|---|
| NARRATOR | 1 | Bill - Wise, Mature, Balanced | pqHfZKP75CvOlQylNhV4 | older American, wise, balanced | NARRATOR_1_Bill.mp3 |
| NARRATOR | 2 | George - Warm, Captivating Storyteller | JBFqnCBsd6RMkjVDRZzb | British, warm; may lean audiobook | NARRATOR_2_George.mp3 |
| NARRATOR | 3 | Brian - Deep, Resonant and Comforting | nPczCjzI2devNUz1ZuMX | deep, comforting | NARRATOR_3_Brian.mp3 |
| KAGARI | 1 | Will - Relaxed Optimist | bIHbv24MWmeRgasZH58o | relaxed young adult | SAM_1_Will.mp3 |
| KAGARI | 2 | Jack John - Conversational and Upbeat | unknown (account voice, PVC) | conversational, may be too upbeat | SAM_2_JackJohn.mp3 |
| KAGARI | 3 | Chris - Charming, Down-to-Earth | iP95p4xoKVk53GoZ742B | down-to-earth, casual | SAM_3_Chris.mp3 |
| KADE | 1 | Eric - Smooth, Trustworthy | cjVigY5qzO86Huf0OWal | smooth, friendly | KADE_1_Eric.mp3 |
| KADE | 2 | Liam - Energetic, Social Media Creator | TX3LPaxmHKxFdv7VOQHJ | young, energetic | KADE_2_Liam.mp3 |
| KADE | 3 | Callum - Husky Trickster | N2lVS1w4EtoT3dr4eOWO | husky, sly | KADE_3_Callum.mp3 |
| SUGI | 1 | Roger - Laid-Back, Casual, Resonant | CwhRBWXzGAHq8TQ4Fs17 | laid-back, resonant | SUGI_1_Roger.mp3 |
| SUGI | 2 | Daniel - Steady Broadcaster | onwK4e9ZLuTAKqWW03F9 | steady, British broadcaster | SUGI_2_Daniel.mp3 |
| SUGI | 3 | Bill - Wise, Mature, Balanced | pqHfZKP75CvOlQylNhV4 | mature, balanced | SUGI_3_Bill.mp3 |
| ANCHOR | 1 | Matilda - Knowledgable, Professional | XrExE9yKIg1WjnnlVkGX | professional | ANCHOR_1_Matilda.mp3 |
| ANCHOR | 2 | Sarah - Mature, Reassuring, Confident | EXAVITQu4vr4xnSDxMaL | mature, confident | ANCHOR_2_Sarah.mp3 |
| ANCHOR | 3 | River - Relaxed, Neutral, Informative | SAz9YHcvj6GT2YYXdXww | neutral, informative | ANCHOR_3_River.mp3 |


## Narrator Bill delivery tests
Voice: Bill - Wise, Mature, Balanced (voice_id pqHfZKP75CvOlQylNhV4). Model Eleven v4, similarity 75%, one generation each (variant 1).

| Test | Stability | File | Text |
|---|---|---|---|
| A (looser, warmer) | 35% | NARRATOR_Bill_testA.mp3 | [softly] He got tested at thirteen, same as everybody. Stood in line behind a girl who set her own sleeve on fire. |
| B (intimate tags) | 50% | NARRATOR_Bill_testB.mp3 | [quietly, like remembering] He got tested at thirteen... same as everybody. [small exhale] Stood in line behind a girl who set her own sleeve on fire. |
| C (slow, breaths) | 40% | NARRATOR_Bill_testC.mp3 | [warm, slow] He got tested at thirteen. Same as everybody. ... Stood in line behind a girl who... set her own sleeve on fire. [faint smile] |

Credits left after tests: 4,183 (page display; may lag by one generation).


## Narrator search 2

Goal: genuinely old man (60s-70s), deep warm bass, slightly gravelly, conversational. Line (no tags): "He got tested at thirteen, same as everybody. Stood in line behind a girl who set her own sleeve on fire." Eleven v4, stability ~40-46% (slider, not exact 45), similarity 75%, variant 1 downloaded. Free plan: premium library voices (Frank Sullivan, Daniel - Gruff Old British Wizard) blocked by upsell, so only free-usable voices were tested. NOT listened to by the agent; Kagari must judge.

| # | Voice | voice_id | Library description / tags | File |
|---|-------|----------|----------------------------|------|
| 1 | The Pharaoh - Wisdom Bearer | not readable via tools (copy from app) | "A warm and close grandfather who captivates with his stories and his voice." English/American, Narration, 100.8K users | NARRATOR2_1_ThePharaoh.mp3 (s40) |
| 2 | Michael Moody - Grandfatherly warm and deep | not readable | "Like coming home to grandpas house... rich, warm, velvety, full of wisdom." English/American, Narration, 35.7K users | NARRATOR2_2_MichaelMoody.mp3 (s46) |
| 3 | Grandfather Joe - Gentle, warm & wise | not readable | Old-age British RP, nature-documentary storyteller, Conversational, 187K users (British, likely too polished) | NARRATOR2_3_GrandfatherJoe.mp3 (s46) |
| 4 | Afterlight Narrator Design (Voice Design, saved, preview 1 of 3 chosen unheard) | not readable (in URL voice_id, redacted by tool) | Prompt: late-60s deep warm resonant bass, slightly gravelly, unhurried, grandfather, not an announcer | NARRATOR2_4_AfterlightNarratorDesign.mp3 (s46) |

Other design previews (same prompt, script = test line): NARRATOR2_design_preview1.mp3, _preview2.mp3, _preview3.mp3. Only preview 1 is saved as the voice.
Other English candidates seen, not tested: Frank Sullivan (late 60s, raspy, US-NY, premium), Daniel - Gruff Old British Wizard (premium), Russel - Raw Cowboy (growl, character), Declan Sage (deep husky American, 686K users).

Credits left: ~3,500 (page showed 3,624 before the last generation).

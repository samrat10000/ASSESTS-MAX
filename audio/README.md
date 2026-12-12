# AFTERLIGHT audio (Sam 12-12)

All voices and sound files made for the project. Mirrors the private `afterlight` Blender repo.
Voices are ElevenLabs, model Eleven v4, stability 50%, similarity 75%.

## Locked cast (who speaks as whom)

| Character | Voice | Where they speak in Ep1 |
|---|---|---|
| ANCHOR (news reader) | Sarah | Part 1, the TV news in the laundromat |
| KAGARI (hero) | Will | Parts 2, 3, 7 |
| KADE (team leader) | Eric | Parts 2, 4, 5 |
| SUGI (director) | Roger | Part 3 |
| NARRATOR | Bill, delivery test C (slow, 40% stability) | Not recorded yet. Narrator lines postponed (Sam 12-06). |

## Ep1 lines: `ep01/vo/`

Final pick for every line is **`_v2.mp3`** (Sam 12-06). `_v1` is the unused first variant.
Text is in `ep01/LINES.md`. Generation notes are in `ep01/vo/VO_LOG.md`.

| ID | Part | Time in part | Character (voice) | Line | Final file |
|---|---|---|---|---|---|
| A01 | 1 | 3-10 s | Anchor (Sarah) | "Ten years ago tonight, Haru Ishida drove into the Lantern Crossing rift." | A01_v2.mp3 |
| A02 | 1 | 3-10 s | Anchor (Sarah) | "Two hundred and four people died. Police still list Ishida as missing." | A02_v2.mp3 |
| A03 | 1 | 3-10 s | Anchor (Sarah) | "...the vehicle was never recovered." | A03_v2.mp3 |
| K01 | 2 | 4-12 s | Kade (Eric) | "Rank?" | K01_v2.mp3 |
| G01 | 2 | 4-12 s | Kagari (Will) | "None." (answers K01) | G01_v2.mp3 |
| K02 | 2 | 12-17 s | Kade (Eric) | "Then you're carrying. Try not to drop anything. It's worth more than you are." | K02_v2.mp3 |
| K03 | 2 | 45-50 s | Kade (Eric) | "Bring the car. And keep your lights off in there." | K03_v2.mp3 |
| S01 | 3 | 15-25 s | Sugi (Roger) | "Your brother does honest work for us. Carries things. ...We'd rather see you at the front. It's safer. For both of you." | S01_v2.mp3 |
| G02 | 3 | 40-50 s | Kagari (Will), as a voicemail left for his sister, heard on her phone | "Hey. Late one tonight. There's rice in the... cooker thing. Eat something, okay? ...Okay. Bye." | G02_v2.mp3 |
| K04 | 4 | 6-12 s | Kade (Eric) | "Boss dies, door opens. Till then nobody leaves. Stay behind the car." | K04_v2.mp3 |
| K05 | 4 | 45-55 s | Kade (Eric) | "Lights off. Everybody. ...They go for light. And noise." | K05_v2.mp3 |
| K06 | 5 | 8-14 s | Kade (Eric) | "Sorry, kid. Somebody has to be loud." | K06_v2.mp3 |
| G03 | 7 | 30-34 s | Kagari (Will) | "My turn." | G03_v2.mp3 |

Part and time come from `episodes/ep01-the-last-train/story/SCRIPT.md` v2.1 in the `afterlight` repo.
The audio files were not listened to by the agent that made them.

## Casting auditions: `casting/`

The same test line read by 3 candidates per role. Chosen voices are marked **PICK**. Notes are in `casting/CASTING.md`.
The file prefix `SAM_` means Kagari: the hero was called Sam before the 12-06 rename.

| Role | Candidates |
|---|---|
| Anchor | ANCHOR_1_Matilda, **ANCHOR_2_Sarah (PICK)**, ANCHOR_3_River |
| Kagari | **SAM_1_Will (PICK)**, SAM_2_JackJohn, SAM_3_Chris |
| Kade | **KADE_1_Eric (PICK)**, KADE_2_Liam, KADE_3_Callum |
| Sugi | **SUGI_1_Roger (PICK)**, SUGI_2_Daniel, SUGI_3_Bill |
| Narrator, round 1 | NARRATOR_1_Bill, NARRATOR_2_George, NARRATOR_3_Brian |
| Narrator, Bill delivery tests | NARRATOR_Bill_testA / testB / **testC (PICK)** |
| Narrator, round 2 (old grandfather voice, still open) | NARRATOR2_1_ThePharaoh, _2_MichaelMoody, _3_GrandfatherJoe, _4_AfterlightNarratorDesign, plus design_preview1-3 |

## Sound effects: `ep01/sfx/`

Short WAV beds and hits. No script or mix file wires them to an exact shot yet.
Known use is from the Part 1 sound plan (`SOUND_CUES.md`, `SCRIPT.md`): the laundromat bed is rain, washer hum and a CRT whine.

| File | What it is | Where it goes |
|---|---|---|
| rain.wav | rain on glass, loop | Part 1, opening laundromat window (0-3 s onward) |
| washer.wav | washer drum rumble, loop | Part 1, laundromat bed |
| hum.wav | low electric hum, loop | Part 1, fluorescent / CRT bed |
| static.wav | TV static | Part 1, CRT / news TV |
| click.wav, keys.wav, popup.wav | UI clicks, keys, notification | phone and UI moments (voicemail notification, Part 3) |
| door.wav | door | stair door, train doors (Parts 3-4) |
| engine.wav | car engine | Kagari's hatchback (Parts 4-7) |
| motif.wav | theme motif | not placed yet |

Where a "Where it goes" cell says Part and shot, it is the planned use, not a confirmed mix.

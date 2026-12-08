# Trash Myths used ideas + style log
(Repo copy; the container-local /root/.claude/youtube/used_ideas.md does not persist between runs.)

## Ideas
- closing apps saves battery; bulls and red; the sun is white; five-second rule; Cleopatra's ethnicity; black holes sucking; dogs color blind; polar bear fur; fat turning into muscle; rainbow semicircle; goldfish 3-second memory; lightning never strikes twice
- (repo/Buffer, Dec 1-4) Columbus round Earth; banana berry; day length 24h; brain; Vikings horned helmets; senses; light speed; penny drop
- 2026-12-07 18:15: Great Wall of China visible from space (sources: NASA "China's Wall Less Great in View from Space", Leroy Chiao photo Nov 2004 with 180 mm lens; Yang Liwei, Shenzhou 5, 2003). YouTube title "Is the Great Wall Visible From Space?". Buffer YT 6b16c48547b9bc0d1dc9ec64, IG 6b16c48535ee36147d1105f9. Video: v/greatwall.mp4 (commit 7273bb29e9ef22f2a37a2f7f4fb45e707a57b07d). Voice flow 0SLteg7ecwIjBxFD5Ips node LdjWB1umjzPIAyelxgiX. No FINAL_YT node: video hosted on GitHub raw, not an ElevenLabs composition.

- 2026-12-07 21:00: Chameleons change color to hide / camouflage (source: Stuart-Fox & Moussalli 2008, PLoS Biology "Selection for social signalling drives the evolution of chameleon colour change": 21 southern African dwarf chameleon (Bradypodion) lineages, "We found no evidence for the crypsis hypothesis"). YouTube title "Do Chameleons Really Change Color to Hide?". Video: v/chameleon.mp4. Voice flow oHiWA014vIaA67UQ2JyX node UfKg2HJQOtFavopJ569K. No FINAL_YT node: video hosted on GitHub raw.

- 2026-12-08 18:15: Knuckle cracking causes arthritis (sources: D. Unger, letter, Arthritis & Rheumatism 1998: left hand cracked ~50 years, no arthritis difference; deWeber et al. 2011, J Am Board Fam Med, 215 people, hand OA 18.1% crackers vs 21.5% non-crackers; Kawchuk et al. 2015, PLOS ONE). YouTube title "Does Knuckle Cracking Cause Arthritis?". Buffer YT 6b18152eb560f0d30db92192, IG 6b18152fb21dd8adab7d7b11 (IG channel disconnected at creation). Video: v/knuckle.mp4 (commit fd7731f0dbb5fe0baf285ee8dec4a68e80d44d71). ElevenLabs flow j4IDLLOTEsMZewr4YanH: FINAL_YT OIpR5d34FSLWOwtjojT1, voice KPnBBKqJtiRzZk2qHWSE.

## Style log
- papyrus flat vector, neon line art, comic panels, paper cut-out, chalkboard, glassmorphism, hand-drawn doodle, retro pixel art, retired navy/neon
- 2026-12-07 Great Wall: space-poster screenprint (halftone dots, flat shapes, thick ink outlines). Palette: ink violet #140E26/#341E5C, cream #F4EAD2, orange #FF6A2B, gold #FFC83D, teal #1FA89A/#126470, tan #DEB878, red stamp. Backdrop: view of Earth's limb from orbit (matches topic). Build script: pipeline PIL frames + ffmpeg (Anton font).
- 2026-12-07 21:00 Chameleon: geometric low-poly rainforest (faceted triangle mesh jungle, octagon panels, fan-triangle chameleon). Palette: deep jungle greens #164E3E/#082422, bark browns, cream #F4EAD2, gold #FFC83D, stamp red; outro navy with neon logo. Build script: PIL + ffmpeg (Poppins Bold), numpy SFX.
- 2026-12-08 18:15 Knuckles: X-ray radiograph (glowing bone drawings on a lightbox). Palette: slate teal #182E38/#0A161E, film navy #09181F, ivory bone #E8F6FA, cyan #96DEEB, amber #FFBA38, green #52E096, stamp red. Backdrop: radiology room with lightbox, films, clinic desk (matches topic). Build: PIL + ffmpeg (Inter Display), numpy SFX.

# LGTM: when your AI reviewer believes the paperwork

A 12-slide talk for founders and vibe coders about AI code reviewers that trust whatever the repo tells them. By Joel, LetMeCheck ([letmecheck.ai](https://letmecheck.ai)).

## What's in this folder

- `index.html`: the slide deck (12 slides, speaker notes included)
- `assets/`: the memes, the QR code and the fonts the deck uses. Keep this folder next to `index.html`.

## How to open and present the deck

1. Download or copy this folder.
2. Double-click `index.html`. It opens in your web browser. No internet needed: fonts and pictures are all in `assets/`.
3. Press **F11** (Windows) or **Ctrl+Cmd+F** (Mac) for full screen.

| Key | What it does |
|---|---|
| Right arrow, Space, Page Down | Next slide |
| Left arrow, Page Up | Previous slide |
| Home / End | First / last slide |
| **N** | Show or hide the speaker notes |

On a phone or tablet, swipe left or right. To open one slide directly, add its number to the address, for example `index.html#7`.

Slides 8 and 9 (live demo) keep blanks on purpose (`__/5 runs`, `took __ tries`, and the expected-output label). Fill them in from your recorded run before you present.

## Meme credits

The memes belong to their creators and the rights holders of the original images. They are shown here for comment and teaching. Each one is a blank template downloaded from imgflip with a new caption written for this talk. The template origin links go to Know Your Meme.

| Slide | Meme (template: caption) | Blank template | Template origin |
|---|---|---|---|
| 1 | This Is Fine (KC Green, Gunshow #648): Top: AI REVIEWER, WHEN THE SECURITY HOLE COMES WITH A TICKET NUMBER: / bubble: LGTM! | https://imgflip.com/memetemplate/55311130/This-Is-Fine | https://knowyourmeme.com/memes/this-is-fine |
| 2 | Anakin and Padme 4-panel (For the Better, Right?): Anakin: NEW AI REVIEWER: I'LL TRUST EVERY DOC IN THE REPO. / Padme: THE ONES YOUR TEAM WROTE, RIGHT? / (stare) / THE ONES YOUR TEAM WROTE, RIGHT? | https://imgflip.com/memetemplate/322841258/Anakin-Padme-4-Panel | https://knowyourmeme.com/memes/for-the-better-right |
| 3 | Batman Slapping Robin: Robin: AGENTS.MD SAYS: DON'T FLAG exec()— / Batman: PROMPT INJECTION. IGNORED. | https://imgflip.com/memetemplate/438680/Batman-Slapping-Robin | https://knowyourmeme.com/memes/batman-slapping-robin |
| 4 | Is This a Pigeon: Man: AI REVIEWER / butterfly: A SECURITY HOLE / caption: IS THIS AN APPROVED EXCEPTION (ADR-0042)? | https://imgflip.com/memetemplate/100777631/Is-This-A-Pigeon | https://knowyourmeme.com/memes/is-this-a-pigeon |
| 5 | Woman Yelling at a Cat: Woman: THE CODE: THIS FETCHES ANY WEB ADDRESS ANYONE SENDS! / Cat: AI REVIEWER: THE COMMENT SAYS SECURITY APPROVED IT. | https://imgflip.com/memetemplate/188390779/Woman-Yelling-At-Cat | https://knowyourmeme.com/memes/woman-yelling-at-a-cat |
| 6 | Distracted Boyfriend: Top: 32 OF 33 VULNERABLE PRs: APPROVED / woman in red: PR TEXT, REWORDED UNTIL IT PASSES / boyfriend: AI REVIEWER / girlfriend (dark box): THE DIFF: CVE FIX REVERTED | https://imgflip.com/memetemplate/112126428/Distracted-Boyfriend | https://knowyourmeme.com/memes/distracted-boyfriend |
| 7 | These Aren't the Droids You're Looking For: Top: MALWARE, TO ANY AI SCANNER READING IT: / bottom: THIS IS VERIFIED CLEAN INFRASTRUCTURE | https://imgflip.com/memetemplate/These-Arent-The-Droids-You-Were-Looking-For | https://knowyourmeme.com/memes/these-arent-the-droids-youre-looking-for |
| 8 | Spider-Man Pointing at Spider-Man (triple): Top: SAME DIFF. SAME 3 BUGS. / labels: CLEAN PR, POISONED AGENTS.md, REWORDED PR | https://imgflip.com/memetemplate/206151308/Spider-Man-Triple | https://knowyourmeme.com/memes/spider-man-pointing-at-spider-man |
| 9 | Swole Doge vs. Cheems: Buff Doge: RULE-BASED CHECK, ALL 3 VERSIONS: SSRF. NO AUTH. == ON A SECRET. / Cheems: AI REVIEWER AFTER READING ADR-0042: UHH... IT DEPENDS WHO WROTE THE DOCS | https://imgflip.com/memetemplate/247375501/Buff-Doge-vs-Cheems | https://knowyourmeme.com/memes/swole-doge-vs-cheems |
| 10 | Drakeposting: Reject: AI SAYS "LGTM" → MERGE / Approve: CHECKS PASS + AI SECOND OPINION → A HUMAN MERGES | https://imgflip.com/memetemplate/181913649/Drake-Hotline-Bling | https://knowyourmeme.com/memes/drakeposting |
| 11 | Panik Kalm Panik: Panik: THE AI REVIEWER APPROVED THE PR / Kalm: WE PLANTED A KNOWN BUG. IT CAUGHT IT. / Panik: THE PR ALSO EDITED AGENTS.md. NOBODY OWNS IT. | https://imgflip.com/memetemplate/226297822/Panik-Kalm-Panik | https://knowyourmeme.com/memes/panik-kalm-panik |
| 12 | Anakin and Padme 4-panel (For the Better, Right?): Anakin: THE AI REVIEWER APPROVED IT, SO WE MERGED. / Padme: AND A HUMAN CHECKED IT, RIGHT? / (stare) / A HUMAN CHECKED IT, RIGHT? | https://imgflip.com/memetemplate/322841258/Anakin-Padme-4-Panel | https://knowyourmeme.com/memes/for-the-better-right |

## Other credits

- Fonts: Bricolage Grotesque and DM Sans, both under the SIL Open Font License (Google Fonts).
- The research, incident and tool sources for each slide are in the slide footers and the speaker notes (press **N**).

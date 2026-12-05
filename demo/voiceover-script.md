# ChatLedger — demo video voiceover script

- Length: 2–3 minutes max (target ~2:15). English narration, read verbatim.
- Visual: screen recording of the app. UI shown in Chinese first, then
  switched to English on camera (1:20). No on-camera appearance required.
- All names and phone numbers on screen are the fictional sample data
  (§2.5 of the builder spec) — never real customer data.

## Full narration (~280 words)

**[0:00–0:15 — Hook: the problem]**
Every evening, sales agents copy the day's orders out of a group chat by
hand. Thirty minutes, and one wrong phone number breaks the ledger.

**[0:15–0:45 — Paste + Parse]**
This is ChatLedger. Paste the messages — tally lines like "Zhang San, five
orders", and one block per order with the customer, the phone number, and
the device. Click Parse. Done. Counts, ledger, and summary — in seconds.

**[0:45–1:20 — Edit + colours]**
Every row is colour-coded, exactly like the paper ledger. Green means
active, red means not activated, orange means returned. Click a status to
change it, and the summary updates live. Counts are editable too — fix a
number, and the totals follow.

**[1:20–1:50 — English toggle + export]**
Switch to English, and the whole interface follows. One click, and the
spreadsheet is ready — the merchant ledger, and a daily summary sheet.
Same colours, same numbers, ready to file.

**[1:50–2:15 — Privacy + what's next]**
Nothing leaves the device. No account, no upload, no server — the file is
built right here in your browser. Next: CSV import, and a monthly roll-up
across days. Paste. Parse. Done.

## Shot list

| Time | Shot | On screen |
|------|------|-----------|
| 0:00–0:15 | Messy chat dump in the paste box | Raw pasted messages, unparsed |
| 0:15–0:45 | Click *Load sample*, then *Parse* | Counts table, ledger, summary appear |
| 0:45–1:20 | Click a status cell twice (→ 未激活 red, → 退 orange); edit a count 5 → 7 | Row recolours, summary updates live |
| 1:20–1:50 | Click *English*; click *Export Excel*; open the downloaded file | Two sheets, coloured rows visible |
| 1:50–2:15 | Back to the app; privacy badge in frame | "100% local" badge; end card with repo link |

## Production notes

- Record with headless Chromium (`video: 'on'`) driving the demo flow,
  or any screen recorder at 1280×720 or above.
- Voiceover: read the script above verbatim. If no voiceover is ready,
  ship with on-screen captions instead — never miss the deadline for audio.
- Assemble to mp4 (H.264). Finished file: `demo/chatledger-demo.mp4`
  (kept in the workspace, NOT in the public repo — the repo links the
  YouTube URL).

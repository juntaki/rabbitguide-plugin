---
name: build-audio-guide
description: Use when the user wants to create, translate, review or publish a museum or gallery audio guide in Rabbit Guide (exhibit scripts, photos, languages, venue and guide names).
---

# Building an audio guide in Rabbit Guide

Work through the Rabbit Guide tools. Always call `read_capabilities` first: it returns the venue, its languages, what this connection is allowed to do, and the workflow.

1. **Look before writing.** `read_guides` and `read_guide` show the existing guides and exhibits. Do not recreate what exists.
2. **Draft the guide.** `write_guide_create` for a new guide, then `write_exhibit_create` per exhibit (title, category, script). For many exhibits at once, use `read_import_preview` and then `write_exhibits_import`. Photos are step 3.
3. **Add photos.** For each exhibit photo or the cover, call `write_photo_upload_url` and run the returned command with the original file (`curl -sS --fail-with-body -T <file> '<url>'`). Do not convert it to base64, resize or rotate it: the server does that. HEIC must be converted to JPEG. Processing is asynchronous, so a successful upload does not mean the photo is attached: after sending them all, check `read_photo_status` until each is `done`, waiting `retryAfterSeconds` between reads. Report `failed` ones with their message; if nothing moves for 15 minutes, stop and tell the user. Without a shell, ask the user to add photos in the admin screens. The cover of a published guide changes for visitors as soon as it is processed, so confirm before replacing it.
4. **Write for the ear.** A script is read aloud by a synthetic voice: short sentences, no tables, no symbols that cannot be spoken. The script is also what visitors read, so write names and terms in their usual spelling, not in kana to fix the pronunciation (step 5 does that). Keep each exhibit to about one minute unless asked otherwise.
5. **Set pronunciations (Japanese speech only).** For names, hard words and mixed spellings (花こう岩), and for any word the user says was read wrongly, ask `read_pronunciations` with `words` how they will be spoken. Register a misread word with `write_pronunciations_set` (`surface` as written in the script, `reading` in hiragana or katakana). `none` only means the dictionaries do not change the word, so register it when it was misread or is likely to be, and you are sure of the reading; otherwise ask the user, never guess a proper noun. Check the returned excerpts: if the word also hits inside another word, use a longer surface or register that longer word too (a reading equal to the surface leaves it as written). `reading: ""` removes an entry. The shown text does not change, and visitors hear the new reading only after the guide is published again.
6. **Translate.** `write_language_add` adds a language and returns what is missing; `read_translations` with `only: "todo"` lists what to translate; write them with `write_translations_set` (a translation must keep the script's lines). Venue, guide and category names are translated too (`write_venue_names`, guide names, category translations).
7. **Check, then publish only on request.** `read_publish_preview` shows what would change. Publishing makes the guide visible to visitors, so call `write_guide_publish` only when the user clearly asks and this connection has publish rights. Deleting exhibits and unpublishing are destructive: confirm first.

If a tool refuses because the connection lacks a right, tell the user which right is needed; they can reconnect with a wider choice on the consent screen.

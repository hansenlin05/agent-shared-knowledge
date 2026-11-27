# Creation Research

For document types that are unfamiliar, check the standard composition, readability limits, and common failure modes on the web before writing. Keep the reusable conclusions here so the next document of the same kind starts from them. Strip project names, figures, and paths. Keep only what applies again to the same document type.

## Speaking scripts for native-English presentations

- A talk is built in five parts: opening, context, main body, summary, close and Q&A.
- Each part needs a signpost phrase so the listener knows where the talk is going.
- Memorise only the first and last sentence of each part. The middle is three to five cue words spoken naturally, not a written-out paragraph.
- Budget about one minute per slide.
- In a Word template, narrow margins (0.5 inch) fit a multi-slide speaking table on one page. Shade the one block that is already filled so placeholders stay obvious.
- Common failure modes: reading the slide aloud, memorising the whole script word for word, and moving between parts with no signpost.

## Closing / call-to-action slide

- One action and one message per slide. Keep the ask short, roughly 8 to 12 words.
- Readability floors: headline at or above 40 pt, body at or above 24 pt.
- Use strong contrast and generous negative space. Put copy over the dark zone of an image, not over the subject.
- A full-bleed background image works well, but check for a generated-image watermark and remove it before cropping to the target ratio.
- Common failure modes: too much text, body type below the floor, text placed over the photo subject.

## Slide text and readability

- Titles, labels, bullet points and standalone short lines carry no terminal full stop, even when the line is a complete sentence. Connected body prose and verbatim quotations keep normal punctuation. Never strip dots from decimals, versions, abbreviations, filenames or URLs.
- Keep one idea per line. A common ceiling is six lines with about six words per line. If a slide needs more than that, split the slide instead of shrinking the type.
- Readability floors in a normal room: body about 24 pt or higher, headline about 40 pt. Larger rooms raise both. Check from the back row; for shared screens, preview at 50% zoom.
- Use a sans-serif body face, one consistent theme, high contrast and white space around text and images. Avoid all caps outside titles, underlined emphasis and decorative faces in body text.
- Slides cue the speaker rather than replace the speaker. Every visual should carry meaning and match the theme; drop decoration that does not support the point.
- Common failure modes: a period at the end of every short line, text walls, shrinking type to fit, mixed fonts or themes, and dense copy over the photo subject.

## Reference files that lock a single source of truth

- When one number appears in several deliverables, lock each figure to its source and year label in one table before using it anywhere. Without this, the same fact drifts apart across documents.
- A submission checklist with explicit dates and one checkbox per requirement catches omissions close to a deadline.

## Slides as the team's only Q&A cue resource

- Generic presentation advice says slides are cues, not manuscripts, and that full explanation belongs in speaker notes. When a group agrees that the submitted deck is the only material members may look at during Q&A, that constraint overrides the usual advice: keep the on-slide text that carries numbers, model statements and limitations instead of trimming it for style. Do not silently apply readability rules that delete content the team needs to retrieve.
- If extra appendix slides are not allowed, convert them into anchors on the existing pages: every likely question should map to a visible slide number, table cell or code line. A single shared question bank with those anchors is more useful than per-person notes because any member can be asked any question.
- Strong Q&A answer shape: restate the question briefly, give the conclusion first, point to one piece of evidence on a named slide, then state the limitation or next step. Keep it to roughly 30 to 45 seconds. "As shown on slide X" is a safe bridge back to prepared material.
- Team logistics: one person should drive the deck during Q&A so nobody scrolls in front of the audience; other members answer in turn rather than piling on after a correct answer. Rehearse being asked by non-specialists, not only by the person who prepared that slide.
- The most useful predicted questions come from gaps between an earlier approved proposal and what was actually implemented, not from generic question lists. Reconcile those gaps before defence so a questioner cannot force an improvised explanation.

## Editing a shared slide deck safely

- Before overwriting a shared file, check for co-authoring lock files and confirm the hash and mtime still match the last known version; recheck immediately before the final write. Keep a local backup of that exact version first.
- When applying bulk text changes, diff the result against the backup by shape ID and geometry. This catches unintended edits that a single-file inspection misses, such as alignment spaces or cover styling collapsed by a blanket double-space cleanup.
- Some text is split across many runs within one paragraph or table cell. Per-run string replacement silently misses patterns that cross run boundaries. For tables and short labels, verify the reconstructed cell text after editing, not just the run you expected to hit.
- Render the edited deck to PDF and view every page before syncing; a wider table or narrowed textbox can reflow lines and create overlap that shape-boundary checks alone will not catch.

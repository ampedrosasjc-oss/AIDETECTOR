# AI writing check

A one-page app that marks the passages in a paper that read as AI-written, explains why, and can help rewrite them. It works with English, Filipino and Taglish.

## What it does

- Takes pasted text or a Word (.docx), PDF, .txt or .md file
- Has Claude write its own short version on the same topic to compare with, then read the paper three times
- Marks only what at least two readings agree on, then reviews each mark and removes weak ones
- Shows the range of scores from the three readings
- Can compare the paper with something you wrote yourself
- Keeps a record of tests on papers whose author you know, to show how often it is right (saved in your browser only)
- Humanize: suggests a rewrite for each marked passage, which you review before using
- Copies the report or the revised paper

## Where it runs

- **Website:** https://ampedrosasjc-oss.github.io/AIDETECTOR/ opens papers and counts writing patterns. The AI check and Humanize need Claude, so the site copies the paper and links to the app.
- **Full app:** https://claude.ai/artifact/6pirf3AsWojWfBbMEZL4fv runs everything. It needs a Claude account.

Everything is in `index.html`. There is no build step.

## Limits

- The percentage is a judgement of writing style, not proof of who wrote a paper. Its accuracy has not been measured.
- Human writing can be marked by mistake, especially formal English by second-language writers.
- It does not match Turnitin's score and does not check for plagiarism.
- Rewritten passages are still AI-assisted. Follow your school's rules on saying so.

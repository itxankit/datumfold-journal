# Building Datumfold

[Daily evidence notebook](EXAMPLES.md) · GitHub runs a small experiment with synthetic data each day.

I started Datumfold on 23 November 2026 to answer a question I kept coming back to. When someone sends me a file, what can I actually check about where it came from?

## The first 35 days

This is a look back. I’ve grouped days where I didn’t keep separate notes.

- **Day 1 · Nov 23** — Started the project. The first problem was how to investigate an image.
- **Days 2–5 · Nov 24–27** — I don’t have dated notes for these days.
- **Day 6 · Nov 28** — Saved the research and compared three design directions. The main idea was to keep the original file in view while reading the findings.
- **Day 7 · Nov 29** — Built the local image viewer. A raw model score looked too easy to mistake for a percentage, so the report needed to explain what the number meant.
- **Day 8 · Nov 30** — Added video, speech and text checks. Kept a record of each attempt so a retry wouldn’t erase the earlier story.
- **Day 9 · Dec 1** — Recorded the first browser trials for the expanded app.
- **Days 10–23 · Dec 2–15** — Compared image detectors. Saving a photo again can change the score, so I started looking at what happens to real photos as well as generated ones.
- **Day 24 · Dec 16** — Used a new design for the home page and the six ways to submit evidence.
- **Day 25 · Dec 17** — Fixed a browser restart problem. Chrome could open the page again but couldn’t send a new file. Tested all six modes after closing and reopening Chrome.
- **Days 26–33 · Dec 18–25** — Looked more closely at camera photos, screenshots and JPEG compression. A detector that catches more generated images can also flag more genuine photos.
- **Day 34 · Dec 26** — Added an optional research check for Arabic and Russian text. The results still need validation.
- **Day 35 · Dec 27** — Tested a way to drag across the same image crop and compare the original with a noise view. A sharp edge can light up in that view even when nobody has edited the picture. That warning belongs beside the image.
- **Day 36 · Dec 28** — Tested how resizing and JPEG compression affect image checks. The results showed that catching generated images and avoiding false alarms on real photos remain competing challenges.
- **Day 37 · Dec 29** — Compared another image model with the earlier reference. It caught more small compressed generated images, but also flagged more genuine camera photos, so the earlier model remains the reference.

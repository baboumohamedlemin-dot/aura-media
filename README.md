# AURA media

Videos and posting schedule for the AURA Cosmetic Facebook page (Page id 1352766257912316).

- `schedule.json`: one entry per post. `date` is the Mauritania (UTC) date to publish. A scheduled Claude task runs daily, publishes the entry for today whose `posted` is false as a Reel through Windsor.ai (`facebook_organic`, action `create_reel`, `video_url` = `video`, `description` = `caption`), then sets `posted` to true and records `post_id`.
- Products rotate: spray, toothpaste, mouthwash (chlorhexidine), tongue cleaner, L-shaped interdental brushes.
- Marketing plan: https://claude.ai/artifact/525xfFeCvFmE3PHSCwMiCo

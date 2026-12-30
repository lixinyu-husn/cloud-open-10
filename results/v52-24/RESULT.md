# Cloud Result: v52-24

- status: **failed**
- finished: 2026-12-30T03:30:56+00:00
- duration: 0.05s
- files: 1

## Files
- `job.py` (10943 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-10/cloud-open-10/results/v52-24/job.py", line 199, in <module>
    SPEC = {"domain": "media_youtube_rss", "category": "video", "base": "https://www.youtube.com/feeds/videos.xml?channel_id={q}", "kind": "xml_entry", "path": "", "regex": "", "fields": {}, "queries": ["UCXuqSBlHAE6Xw-yeJA0Tunw", "UCBJycsmduvYEL83R_U4JriQ", "UCrMjcqLn0kYYbU-0PhKSxiQ", "UCsXVk37bltHxD1rDPwtNM8Q"], "pages": 1, "cloud": true, "bot": false, "prefix": "", "opts": {}, "note": ""}
                                                                                                                                                                                                                                                                                                                                                 ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```
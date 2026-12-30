# SpotLint

**Catch the wrong promo code before you deliver the cut.** Check a sponsor read against a brief without uploading unpublished captions.

[Try the live demo](https://spotlint.chalky-tern-0388.chatgpt.site/?via=github) · [中文试用](https://spotlint.chalky-tern-0388.chatgpt.site/?lang=zh&via=github) · [Download the offline app](https://github.com/14685871a26-droid/spotlint/releases/latest/download/SpotLint.html)

[Watch both fixes in 32 seconds](https://spotlint.chalky-tern-0388.chatgpt.site/guide#watch) · [下载双语演示视频 · MP4](https://github.com/14685871a26-droid/spotlint/releases/download/v1.1.0/SpotLint.mp4)

## A 20-second test

1. The sample sponsor wants `TRAIL20`. At 00:13 the last character is an O. The link is missing from the description too.
2. Click the timestamp to find the typo. Replace the code, then append the expected link.
3. All five checks should pass. Undo a change, copy the review or print it as a PDF.

[![SpotLint reviewing a sponsor read](demo.png)](https://spotlint.chalky-tern-0388.chatgpt.site/?via=demo)

## Use it with your own cut

Choose **New check** and fill in only the requirements you need. Paste a script or open an SRT, WebVTT or TXT file. Add the copy that will go below the video. Save a JSON brief for a repeat campaign. Use the included examples for a dry run.

- Brand and required wording ignore case. A deadline uses the first matching cue's start time. Plain text needs a manual timing check. The checker skips addresses that begin with HTTP, HTTPS or www when looking for spoken words.
- Codes are case-sensitive. Look for case conflicts and possible one-character typos in codes with digits. These hints need human review.
- Paste the full link in the description, including the path and tracking parameters. Quotation marks and common Chinese punctuation around the link are fine. A www address alone cannot satisfy a link that requires HTTPS.
- Add words to avoid, one per line. Checks cover the supplied copy only.

The individual checker is free. The [standalone web edition](https://14685871a26-droid.github.io/spotlint/) and offline HTML file work in a modern browser with JavaScript enabled. No installation, login or cloud processing. Inputs stay in the current page. Save what you need before closing it.

This is a text check. Verify sound, on-screen graphics, landing pages and disclosure settings yourself. Do not post client files or contact details in public issues.

## For producers

Your editor fixed the code and the link. Did the new cut still hit the deadline? In this example the first brand mention moves from 00:07 to 00:13. [Compare both cuts](https://spotlint.chalky-tern-0388.chatgpt.site/compare?lang=en#comparison) to see exactly what changed. Start a new comparison for your own two caption files. Import a saved brief or enter the requirements and print a local report.

[Video handoff checklist](https://spotlint.chalky-tern-0388.chatgpt.site/guide) · [Example campaign report](https://spotlint.chalky-tern-0388.chatgpt.site/sample.html) · [Ask about a custom agency pilot](https://spotlint.chalky-tern-0388.chatgpt.site/?via=github#agency)

## For podcast editors

The host reads the correct code. The episode notes still say WALK2O. [Follow the two-cut example](examples/podcast/) or [download the bilingual VTT files, notes and brief](https://github.com/14685871a26-droid/spotlint/releases/download/v1.1.2/SpotLint-Podcast.zip). You can check a sponsor segment without sharing the recording. Listen back to verify the spoken words and exact timing.

## Offline access

Open the hosted checker online first. On supported devices, use your browser's install or home screen option. The app keeps a spare copy of the checker in browser storage. Export your work before leaving. Use the downloadable HTML if you need a backup independent of your browser cache.

## 中文

交片前，把品牌要求和字幕、视频简介放在一起核对。点击时间码定位口播，修正优惠码，补上指定链接。支持中英文界面、SRT、VTT、TXT、导出报告和离线使用。请另行检查实际录音、画面和平台声明。

播客剪辑也可以用。[下载两版口播字幕、节目简介和要求模板](https://github.com/14685871a26-droid/spotlint/releases/download/v1.1.2/SpotLint-Podcast.zip)，[按步骤核对](examples/podcast/)简介里的错码和赞助商首次出现时间。

[观看 32 秒演示](https://spotlint.chalky-tern-0388.chatgpt.site/zh-guide#watch) · [对比两版字幕](https://spotlint.chalky-tern-0388.chatgpt.site/compare?lang=zh#comparison) · [交片清单和模板](https://spotlint.chalky-tern-0388.chatgpt.site/zh-guide) · [团队试点](https://spotlint.chalky-tern-0388.chatgpt.site/?lang=zh&via=github#agency)

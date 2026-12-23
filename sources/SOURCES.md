# Sources and capture log

Every original source behind the hub, with how it was captured. All captures used Apify.

## e001: Claude Opus 5.5 + 13 free GitHub repos = your own editing desk

| Source | Type | Author | Published (UTC) | Captured | Method |
|---|---|---|---|---|---|
| https://x.com/Y0urDumble/status/2123130575230042601 | X post (long-form note) | @Y0urDumble | 18 Nov 2026, 19:05 | 19 Nov 2026 | `xquik/x-tweet-scraper` (text + expanded links), `apidojo/tweet-scraper` (replies) |

## e002: How to build a 2.5D motion studio with Opus 5.5 (Full Course)

| Source | Type | Author | Published (UTC) | Captured | Method |
|---|---|---|---|---|---|
| https://x.com/Y0urDumble/status/2115164938884862375 | X Article | @Y0urDumble | 27 Oct 2026, 19:33 | 19 Nov 2026 | `xquik/x-article-scraper` (full content blocks) |
| https://x.com/claudeai/status/2102435511222890900 | Embedded post: Opus 5.5 launch | @claudeai | 22 Sep 2026, 16:31 | 19 Nov 2026 | `xquik/x-tweet-scraper` |
| https://x.com/alexalbert__/status/2102458348511879448 | Embedded post: Blender claymation | @alexalbert__ | 22 Sep 2026, 18:01 | 19 Nov 2026 | `xquik/x-tweet-scraper` |
| https://x.com/claudeai/status/2103515655760982273 | Embedded post: first-week highlights | @claudeai | 25 Sep 2026, 16:03 | 19 Nov 2026 | `xquik/x-tweet-scraper` |
| https://x.com/RyanSael/status/2102591147927654847 | Quoted inside the post above | @RyanSael | | 19 Nov 2026 | Text only, from the quoting post |

Replies to the article were not returned publicly by X.

## Media

29 files (14 videos and posters, 1 cover, 8 article images, embedded-post videos) are listed in [media-manifest.json](https://github.com/HossamSalemOnline/Opus-5.5/blob/main/sources/media-manifest.json) with their original X URLs and an Apify backup copy. The fetch-media workflow stores them all in `docs/media/`.

## Rights

All post text, prompts, images and videos belong to their authors (@Y0urDumble; @claudeai, @alexalbert__ and @RyanSael for the embedded posts). This archive is for personal reference.

## e003 · Riley Brown, v2 launch (captured 1 Dec 2026)
| Source | Method |
|---|---|
| [Launch post](https://x.com/rileybrown/status/2126431351914233943), follow-ups [2126431353487204798](https://x.com/rileybrown/status/2126431353487204798), [2126528254211502485](https://x.com/rileybrown/status/2126528254211502485), linked posts [2125004515409571878](https://x.com/rileybrown/status/2125004515409571878) and [2126527809267134681](https://x.com/rileybrown/status/2126527809267134681) | Apify `xquik/x-tweet-scraper` |
| 10 thread replies | Apify `apidojo/tweet-scraper` |
| Video (3 min 23 s, 720p MP4 + poster) | Downloaded by GitHub Actions; speech-to-text pass (`tidytools/audio-transcriber`) found no speech |
| [agentnativeinc/v2](https://github.com/agentnativeinc/v2) README and docs/decisions.md | git clone, read 1 Dec 2026 |

## e004 · Victor M, Kandinsky ImageSR 2.0 (captured 1 Dec 2026)
| Source | Method |
|---|---|
| [Post](https://x.com/victormustar/status/2126768426118992266) | Apify `xquik/x-tweet-scraper` |
| 10 thread replies, including 7 reply images | Apify `apidojo/tweet-scraper` |
| Video (40 s, 1080×1080 MP4 + poster) and 4 demo example images | Downloaded by GitHub Actions |
| [Model card](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0), [demo Space](https://huggingface.co/spaces/kandinskylab/Kandinsky-ImageSR-2.0-Demo), model variants | Hugging Face API |

## e005 · m4lka, Opus 5.6 3D motion studio (captured 23 Dec 2026)
| Source | Method |
|---|---|
| [Post](https://x.com/m4lkxx/status/2135348516251750696) (20 repos, 19 s video), all 20 t.co links expanded | Apify `xquik/x-tweet-scraper` |
| [Article](https://x.com/m4lkxx/status/2135324556688511312), "Claude Opus 5.6: How to Build a 3D Motion Studio (Full Setup)": text, links, cover and 8 card images | Apify `automation-lab/x-articles-scraper` (`xquik/x-article-scraper` now returns nothing on the free plan; `fastcrawler/x-twitter-article-to-markdown` and `parsebird/x-twitter-article-markdown` returned the same text without code; `maximedupre/twitter-article-scraper` failed) |
| The article's code cards (CLAUDE.md, 7 agent files, 9 prompts, probe.py, seam_check.py, tables) and the order of its 11 embedded posts | TinyFish browser fetch of the article page. Some cards came back with line breaks collapsed; breaks restored at row and item boundaries, words unchanged |
| 11 embedded posts: [@m4lkxx](https://x.com/m4lkxx/status/2113276746644750791), [@atlastwts](https://x.com/atlastwts/status/2135113217105895428), [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435), [@axultan](https://x.com/axultan/status/2135136532034093296), [@mikeyk](https://x.com/mikeyk/status/2135098026037571710), [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366), [@claudeai](https://x.com/claudeai/status/2135145195868155910), [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135126951614689371), [@m4lkxx](https://x.com/m4lkxx/status/2114357218405470569), [@AmirMushich](https://x.com/AmirMushich/status/2135153900714160129), [@m4lkxx](https://x.com/m4lkxx/status/2113616994012639345) | Apify `xquik/x-tweet-scraper` (text, stats, video URLs) |
| Author replies under the post and the article | Apify `apidojo/tweet-scraper` with `conversationIds`: none returned |
| 11 videos, 11 posters, 10 images | Downloaded straight from pbs.twimg.com and video.twimg.com in the sandbox (1080p, or 720p for embeds longer than 30 s; images at full 2000 px). No Apify mirror needed |

Capture cost: about $0.03 of Apify credit (7 small runs) plus 3 TinyFish page fetches. Rights: all text, code, images and videos belong to @m4lkxx and to the authors of the embedded posts. This archive is for personal reference.

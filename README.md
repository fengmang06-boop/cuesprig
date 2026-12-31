# CueSprig • Split one podcast SRT into separate subtitle files

A client sends six timestamps for shorts. You already have the full episode SRT. Paste the ranges and get **one SRT per clip** with the original pauses intact. Correct a guest name across the outputs and check the captions that cross a cut. Overlapping selections are welcome. Your video and subtitles stay on your computer.

**[Download CueSprig 1.1 for desktop](https://github.com/fengmang06-boop/cuesprig/releases/download/v1.1.0/CueSprig-1.1.zip)** · [Try one subtitle in the timing calculator](https://fengmang06-boop.github.io/cuesprig/) · [Example results](sample-result.zip) · [中文说明](#中文)

Unzip and open `CueSprig.html` in desktop Chrome or Edge. No installation or account. Personal projects and evaluation are free, with all features. Use files you have permission to edit.

## Paste your editor's time ranges

Open **Try a client brief** to practice with this [three-clip list](client-brief.txt).

```text
00:05 – 00:12 The radio
00:12 to 00:20 First sound
00:06.500 → 00:09.300 Teaser
```

One line per continuous clip. Use minutes and seconds or hours, minutes and seconds. Keep the same list format throughout. You can also copy two or three columns directly from a spreadsheet. The last excerpt reuses a sentence from the first. This is why the same name can appear three times in the output when it only appears twice in the episode.

## Check the sample in a minute

[Episode SRT](episode.srt) and [clip list](clips.csv) are built in. The source line from 4 to 6 seconds straddles the first cut. Only its final second is kept. Check the actual words before release.

1. In **The radio**, edit the first line to `a desk.` for this exercise and check **Checked**.
2. Expand **Correct a name**. Replace `Mya` with `Maya`. Expect three output occurrences from two source cues, because Teaser reuses a line. Review the preview before applying a replacement. It matches exact, case-sensitive substrings.
3. Choose **Export ZIP**. Compare with the [reference ZIP](sample-result.zip). Share SRTs with clients. Keep the JSON review log private because it contains clip labels and source timing.

| Clip | Source seconds | Output cues | First cue starts | Last cue ends |
|---|---|---:|---:|---:|
| The radio | 5–12 | 3 | 0.000 | 7.000 |
| First sound | 12–20 | 2 | 0.700 | 7.800 |
| Teaser | 6.5–9.3 | 1 | 0.000 | 2.800 |

## Use your own episode

Clear the sample. Load or paste your UTF-8 SRT and a CSV like this. Use actual in/out points on the original timeline. Each row makes a separate file.

```csv
Start,End,Name
4.25,28.5,Cold open
00:08:05.000,00:08:36.250,"Answer, part 1"
```

If using LosslessCut, choose **Times in seconds**. Frame exports may have the same header. Fill both endpoints. Verify where the exported video actually starts because keyframe rounding can shift the boundary. Times are rounded to milliseconds. The interval includes the start and excludes the end. A cue ending at the start or starting at the end is omitted. Timestamps are relative to each clip's start, preserving lead-in silence.

- Check every cut word, overlap and cue shorter than 0.5 s. Edit or omit a cue before accepting. The tool cannot infer which words are audible. Rebuilding discards clip edits. Save the export before refreshing.
- Empty clips are listed in `review.json` without an SRT. Labels are sanitized and prefixed with row numbers. Rename to match the video if your player needs it.
- Limits per batch are one plain UTF-8 SRT in chronological order (2 MB, 10,000 cues, no position tags), a 32 KB CSV with up to 100 continuous ranges, 20,000 output cues and 4 million output text characters. No transcription, styling, video cutting, word alignment, internal jump cuts, speed changes or joined timelines. Watch each result before delivery.

## Business use

**[Single-editor v1 business license · US$7 once including applicable tax](https://buy.stripe.com/4gM5kDf0HgeTaBi0zj8Zq0l)**. One editor may use CueSprig v1 on unlimited client or business projects after successful payment. No recurring charges. Download and test first. The program is identical for everyone. The purchase grants permission, with no activation code or extra files. Keep the payment record. Pending, failed, disputed or refunded payments do not qualify. The license is non-transferable. No redistribution of CueSprig. Third-party libraries retain their own licenses in the app.

Published by the seller, MENSSKULL. For support, duplicate payments, refunds or a replacement copy, contact service@mensskull.com with your purchase date and receipt. Never send card details or confidential transcripts. Do not post order information here.

## 中文

[无需下载，先试单条字幕的切点计算](https://fengmang06-boop.github.io/cuesprig/)。下载上方 ZIP，解压后用电脑 Chrome 或 Edge 打开 CueSprig.html，点右上角“中文”。点击清空后导入整期字幕与时间段表。可直接粘贴客户发来的时间单，例如 01:04–01:19 开场，也可以复制表格。每行一条连续短片，用原片时间。修正嘉宾姓名，复核跨切点、重叠与短于半秒的字幕，再导出独立 SRT。刷新会清空编辑结果，请保存输出。工具不读视频，不会自动断词、转录、翻译或剪片。使用前请按实际成片检查切点。

个人项目与评估免费，收费接单及企业用途每位编辑一次性 7 美元。下载相同，付款凭证即为授权依据，详细规则见上文。

[Previous version for v1 users](https://github.com/fengmang06-boop/cuesprig/releases/tag/v1.0.0) · [Report a reproducible issue with fictional captions only](https://github.com/fengmang06-boop/cuesprig/issues)

# When the host says the right code but the show notes don’t

A fictional podcast sponsor wants the first mention by 01:00, a specific introduction, the exact code WALK20 and a case-sensitive link in the show notes. The supplied times represent two excerpted transcript exports. The reserved .example address is for comparison only.

1. Open [Compare two cuts](https://spotlint.chalky-tern-0388.chatgpt.site/compare?lang=en) and select **New comparison**. Use the files in `en`.
2. Import `brief.json` once. Load `A.vtt` on the left and `B.vtt` on the right. On a phone, A appears above B.
3. Copy the contents of each matching `.description.txt` file into its description box. These are the episode notes.
4. The first mention moved from 01:09 to 00:49. B also restores the exact link. But the code in the revised notes ends in the letter O. The transcript says zero.
5. Change `WALK2O` to `WALK20` in B’s notes. All six revised requirements should pass. Recheck the recorded read, sponsor slate and live destination separately.

The report uses the start of the matching cue. Local text checks cannot verify the audio, the redirect or the published episode. The single-script checker and the two-edit comparison are free. A custom batch pilot is optional.

## 主持人念对了，节目简介却写错了

虚构播客《野外笔记》要求 1 分钟内提到赞助商，使用指定开场语和优惠码，保留链接参数大小写。示例为两版带时间码的节选，.example 是演示地址。

1. 打开[中文改稿复核](https://spotlint.chalky-tern-0388.chatgpt.site/compare?lang=zh)，点击「新建对比」，使用 `zh` 目录。
2. 导入 `brief.json`，把 `A.vtt` 和 `B.vtt` 分别导入初版和改稿。将各自的 `.description.txt` 内容粘贴到对应的简介框。
3. 改稿把品牌首次出现从 01:09 提前到 00:49，还改对了链接参数。但节目简介里的优惠码写成了 `WALK2O`，末尾是字母 O。
4. 只把改稿简介中的末尾字母改成数字 0，让它和字幕中的 `WALK20` 一致。六项应全部通过。

时间取字幕起点。发布前请再核对录音、画面和真实落地页。个人检查和两版对比均免费。

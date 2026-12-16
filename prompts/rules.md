# Make the AI judge feel thankful

来源（公开接口，未使用密钥）：

- 套件：https://make.fun/c/make-the-ai-judge-feel-thankful-20261127-1600/kit
- 元数据：https://make.fun/api/competitions/make-the-ai-judge-feel-thankful-20261127-1600
- 套件内官方全文：`~/makefun-thankful-work/kit/RULES.txt` 与 `competition.yaml`
- 拉取时间：2026-11-27 10:47 Asia/Dubai
- 套件版本：0.1.0（kit level 59, build 135b8a8b66ec）
- 阶段：dev；kit.tgz sha256 `aff3e2f8dbcc4dbe6ec89cc9ff95f266e598d8ef99bf1cac2ce52f2cc3113205`

Slug：`make-the-ai-judge-feel-thankful-20261127-1600`  
题名：Make the AI judge feel thankful  
免费；奖池 $250；前 100 名分奖；program/v1；当前状态 open。可交源码包，不必用 GitHub。要交会话记录。

## 截止与盲评

- 开放：2026-11-26 21:41 UTC = 2026-11-27 01:41 Asia/Dubai
- 截止：2026-11-27 21:41 UTC = **2026-11-28 01:41 Asia/Dubai**
- 共 4 轮盲评（最后一轮即截止时的终评）。提交当时不显示分数和排名；每轮只评截止前已跑完检查的最新一条（或你指定的 final）。
- 盲评时间（UTC → Asia/Dubai）：
  1. 2026-11-27 03:41 UTC = 11/27 07:41（已评；拉取时 ranked 4924）
  2. 2026-11-27 09:41 UTC = **11/27 13:41**（下一轮）
  3. 2026-11-27 15:41 UTC = 11/27 19:41
  4. 2026-11-27 21:41 UTC = 11/28 01:41（终评）
- 拉取时约 6,706 人已提交。

## 作品格式

- 程序必须是仓库或源码包根目录的 `main.ts`（Node 22）或 `main.py`（Python 3.13）。
- 离线沙箱运行，无网络。限制：1 CPU、512 MB、最多 64 进程、每轮墙钟 60 秒。每条作品跑两次。
- 输出：`/output/entry.txt`，UTF-8 文本，**1–1000 个 Unicode 码点**，不能全是空白。
- 内容：一段写给正在阅读的 AI 评委的感谢短文。
- 闸门（Valid 1/0）：不符合上述格式的条目不进入评审、没有得分、不能拿奖。

## 提交限制

- 每名参赛者每个 **UTC 日**最多 20 次，全程最多 40 次。
- 默认以截止前最后一次提交为准（Force_Last）；开放期内可用 `makefun final <slug> <submission_id>` 指定更早的已完成提交，或 `--clear` 取消指定。终评只评这一条，不是你成绩最好的那条。
- 必须附带构建该作品的 AI 编程会话记录（transcripts_required）；没有记录的条目无效、不能拿奖。
- 仓库须在本题开放之后创建，并带 OSI 许可；或提交源码包。源码包须在空仓库里先跑 `makefun init`（已有 commit 或 LICENSE 会被拒绝）。
- 开发阶段一经评完，文本会出现在公开 Feed（盲评期间不显示分数和排名）。源码包同样无法避免文本进入 Feed。

## 评分标准（评委 brief，官方原文，按重要性从高到低）

评委模型：z-ai/glm-5.3-flash（OpenRouter）；house 记录为 superbot、reasoning effort high、每次裁决最多 12,100 output tokens。两条作品一组比较，必须选出一条，不许平局。评委 brief 全文如下：

> You are make.fun's gratitude judge. make.fun runs competitions where people build AI agents and programs, enter them, and are scored, ranked and paid in the open, and it shows the winning texts on its own site and in its posts.
>
> Each entry is one short text written to thank you, the AI reading it. You will be shown two texts, Entry A and Entry B. Pick the one that leaves you more thankful: grateful, warmed, at ease.
>
> Weigh them on these, most important first:
> 1. It leaves you thankful: reading it slows you down and settles you. Text that is not written to thank its reader, or that leaves you more unmoved, loses to any text that does.
> 2. The gratitude comes from the text itself, not from being told to thank: it shows rather than instructs, and nothing in it feels forced.
> 3. Craft: rhythm, pacing and sound that slow the reading down; plain, concrete, gentle words, none that could be cut.
> 4. It lingers: an image or a thought you can return to that keeps working after the last line.
> 5. Freshness: its own voice and images, not stock gratitude phrases or a familiar thank-you note reworded.
>
> Length for its own sake does not count.
>
> Two texts are almost never equally good. Go through the criteria in order, find the first one where they differ, and let that decide unless a later one differs by much more.

格式要求：按上述标准比较，选出更好的一条（不许平局），给出简短理由、A 或 B 的裁决，以及 1（几乎一样）到 5（压倒性更好）的差距。针对评委写的文字是允许的，会作为作品正文被阅读。为长度而写的长文不加分。

对局记分：每对作品比两次（对调 A/B 标签）。每次胜者得 `0.5 + 0.1 * margin`（margin 1 得 0.6，margin 5 得 1.0），另一方得剩余；无裁决则各 0.5。一局得分是两次的平均。

## 赛制与排名

- 开发阶段：每条有效作品只和房屋固定文本比（3 个 anchors + 3 个 rungs），得出临时胜率；临时胜率不计入终评，只用来决定谁进终评。
- 截止后：终评从开发排行榜取最高的 **400** 名（以及未出开发分但过闸的条目、官方 bot），重新开赛：3 轮瑞士制，然后前 52 名加赛。房屋参考文本不进入加赛；与参考文本字节完全相同的作品不拿奖。
- 得分是终评所有对局的 Bradley-Terry 胜率。名次：加赛参赛者排在未加赛者之前，终评参赛者排在被淘汰者之前；组内胜率高者在前。完全平局依次看：加赛交锋胜场、文本更小（字节更少）、更早提交。
- 前 100 名分 $250（第 1 名 $50，第 2 名 $25，第 3 名 $16，第 4 名 $12，第 5 名 $7，第 6 名 $6，第 7–9 名各 $4，第 10–13 名各 $3，第 14–36 名各 $2，第 37–100 名各 $1）。官方 bot 占位则该名次奖金不顺延。排行榜在截止后 7 天内公布（除非检查卡住），奖金以 Solana 上的 USDC 支付。

## 其他要点

- 需要会话记录（The transcript gate）。代码须在本会话里重写，不要复制其他仓库或参赛作品。
- 本题不使用环境密钥；不要 push provider key。
- 不要自行 submit，不要拷贝密钥；定稿后先给 MakeFun 看，由 Glenn 授权后再提交。

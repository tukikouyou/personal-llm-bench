# 2026-12 本地模型对比 / ローカルモデル比較 / Local model comparison

[中文](#中文) | [日本語](#日本語) | [English](#english)

## 中文

环境：NVIDIA GB10（统一内存 121GB），Ollama。测试日期：2026-12-21 至 23。
难题共 8 道，由程序判分，每轮满分 8 分，每个模型跑两轮（qwen3-coder-next 只跑一轮）。

### 测试题

| 类别 | 题目 | 内容 |
|---|---|---|
| 写代码 | cron | 计算 cron 表达式的下一次触发时间 |
| 写代码 | regex | 不用 re 库，从零实现正则匹配，且不能指数爆炸 |
| 写代码 | sheet | 实现表格公式计算，含循环引用和错误传播 |
| 修 bug | debug | 用工具修复一个有多处 bug 的小项目，由隐藏测试判分 |
| 推理 | makespan | 两台机器的最短排程 |
| 推理 | seating | 带条件的座位排列计数 |
| 推理 | strings | 带条件的字符串计数 |
| 长文追踪 | ledger | 从约 1.9 万字符的日文记录中追踪变更、订正和取消 |

日报任务：调用工具取得日期、日程和待办，按指定格式生成报告。

### 结果

| | Glimmer 1.5 30B 4-bit (medium) | Glimmer 1.5 30B 4-bit (high) | Glimmer 1.5 30B bf16 | Mistral 5 Nano 95B-A7B q4_K_M | qwen3.8 27B bf16 | qwen4 35B-A3B | qwen3-coder-next q4_K_M |
|---|---|---|---|---|---|---|---|
| 思考强度（难题） | medium | high | medium | high | medium | medium | 关闭 |
| 第 1 轮 / 第 2 轮 | 5 / 6 | 8 / 8 ※3 | 7 / 7 | 7 / 7 ※1 | 4 / 2 ※2 | 3 / 3 | 2.2 / 未测 |
| 写代码 | 3/6 | 6/6 | 4/6 | 4/6 | 1/6 | 0/6 | 0/3 |
| 修 bug | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 0/1 |
| 推理 | 4/6 | 6/6 | 6/6 | 6/6 | 3/6 | 2/6 | 2/3 |
| 长文追踪 | 2/2 | 2/2 | 2/2 | 2/2 | 0/2 | 2/2 | 0.2/1 |
| 输出速度（tokens/s） | 25–41 | 28–51 ※4 | 约 11–16 | 45–48 | 11.5–14 | 60–77 | 56–85 |
| 日报任务 | 约 9 秒 | 未测 | 未测 | 9–12 秒 | 约 20 秒 | 约 3 秒 | 约 3–4 秒 |
| 每轮用时 | 14–16 分钟 | 49–53 分钟 | 48–51 分钟 | 55–57 分钟 ※1 | 153–173 分钟 | 58–64 分钟 | 约 22 分钟 |

- 思考强度不统一：Mistral 没有 medium 档，所以用 high。qwen4 的速度和日报任务也是用 high 测的。
- 输出上限：一般为每次 24000 tokens，qwen4 和 Glimmer (high) 为 48000。
- ※1 Mistral 首次成绩是 7 / 5，失败的 4 题都是到上限被截断。这 4 题用 48000 上限重跑后，2 题通过，2 题仍被截断。每轮用时是首次的时间，不含重跑。
- ※2 qwen3.8 有 1 题超时（2600 秒），3 题到 24000 上限被截断，没有放宽上限重跑。
- ※3 其中 sheet 题两轮分别输出约 2.8 万和 3.4 万 tokens，如果用 24000 上限会被截断。
- ※4 按难题的总用时计算，和其他列的测法不同。
- 每题只有两次样本，差 1–2 分不能说明有明显差距。

## 日本語

環境：NVIDIA GB10（ユニファイドメモリ 121GB）、Ollama。テスト日：2026-12-21〜23。
難問は 8 問、プログラムで採点、1 回 8 点満点。各モデル 2 回実施（qwen3-coder-next は 1 回のみ）。

### テスト問題

| 分類 | 問題 | 内容 |
|---|---|---|
| コーディング | cron | cron 式の次回実行時刻を計算 |
| コーディング | regex | re を使わずに正規表現マッチを実装（指数的な遅延は不可） |
| コーディング | sheet | 循環参照とエラー伝播を含む表計算の数式評価 |
| バグ修正 | debug | 複数のバグがある小さなプロジェクトをツールで修正し、非公開テストで採点 |
| 推論 | makespan | 2 台の機械の最短スケジュール |
| 推論 | seating | 条件付きの座席配置の数え上げ |
| 推論 | strings | 条件付きの文字列の数え上げ |
| 長文の追跡 | ledger | 約 1.9 万文字の日本語記録から変更・訂正・取消を追跡 |

日報タスク：ツールで日付・予定・ToDo を取得し、指定の形式でレポートを作成。

### 結果

| | Glimmer 1.5 30B 4-bit (medium) | Glimmer 1.5 30B 4-bit (high) | Glimmer 1.5 30B bf16 | Mistral 5 Nano 95B-A7B q4_K_M | qwen3.8 27B bf16 | qwen4 35B-A3B | qwen3-coder-next q4_K_M |
|---|---|---|---|---|---|---|---|
| 思考レベル（難問） | medium | high | medium | high | medium | medium | オフ |
| 1 回目 / 2 回目 | 5 / 6 | 8 / 8 ※3 | 7 / 7 | 7 / 7 ※1 | 4 / 2 ※2 | 3 / 3 | 2.2 / 未実施 |
| コーディング | 3/6 | 6/6 | 4/6 | 4/6 | 1/6 | 0/6 | 0/3 |
| バグ修正 | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 0/1 |
| 推論 | 4/6 | 6/6 | 6/6 | 6/6 | 3/6 | 2/6 | 2/3 |
| 長文の追跡 | 2/2 | 2/2 | 2/2 | 2/2 | 0/2 | 2/2 | 0.2/1 |
| 出力速度（tokens/s） | 25–41 | 28–51 ※4 | 約 11–16 | 45–48 | 11.5–14 | 60–77 | 56–85 |
| 日報タスク | 約 9 秒 | 未測定 | 未測定 | 9–12 秒 | 約 20 秒 | 約 3 秒 | 約 3–4 秒 |
| 1 回の所要時間 | 14–16 分 | 49–53 分 | 48–51 分 | 55–57 分 ※1 | 153–173 分 | 58–64 分 | 約 22 分 |

- 思考レベルは統一されていません。Mistral には medium がないため high を使用。qwen4 の速度と日報タスクも high で測定しました。
- 出力上限は原則 1 回 24000 トークン、qwen4 と Glimmer (high) は 48000 です。
- ※1 Mistral の初回は 7 / 5 で、失敗した 4 問はすべて上限での打ち切りでした。上限 48000 で再実行し、2 問が合格、2 問は再び打ち切りとなりました。所要時間は初回のもので、再実行分は含みません。
- ※2 qwen3.8 は 1 問がタイムアウト（2600 秒）、3 問が上限 24000 で打ち切りとなり、上限を上げた再実行はしていません。
- ※3 sheet は 1 回目に約 2.8 万、2 回目に約 3.4 万トークンを出力しており、上限 24000 では打ち切りになります。
- ※4 難問の総所要時間から算出した値で、他の列とは測定方法が異なります。
- 各問 2 回のみのため、1〜2 点の差は明確な優劣とは言えません。

## English

Environment: NVIDIA GB10 (121GB unified memory), Ollama. Test dates: 2026-12-21 to 23.
There are 8 hard tasks, graded by program, for a maximum of 8 points per round. Each model ran two rounds (qwen3-coder-next ran only one).

### Tasks

| Category | Task | Description |
|---|---|---|
| Coding | cron | Compute the next fire time of a cron expression |
| Coding | regex | Implement regex matching from scratch without `re`, with no exponential blow-up |
| Coding | sheet | Evaluate spreadsheet formulas, including circular references and error propagation |
| Bug fixing | debug | Use tools to fix a small project with several bugs, graded by hidden tests |
| Reasoning | makespan | Find the shortest schedule on two machines |
| Reasoning | seating | Count seating arrangements under constraints |
| Reasoning | strings | Count strings under constraints |
| Long-text tracking | ledger | Track changes, corrections and cancellations in a Japanese log of about 19,000 characters |

Daily report task: call tools to get the date, schedule and to-do list, then write a report in a fixed format.

### Results

| | Glimmer 1.5 30B 4-bit (medium) | Glimmer 1.5 30B 4-bit (high) | Glimmer 1.5 30B bf16 | Mistral 5 Nano 95B-A7B q4_K_M | qwen3.8 27B bf16 | qwen4 35B-A3B | qwen3-coder-next q4_K_M |
|---|---|---|---|---|---|---|---|
| Thinking level (hard tasks) | medium | high | medium | high | medium | medium | off |
| Round 1 / Round 2 | 5 / 6 | 8 / 8 \*3 | 7 / 7 | 7 / 7 \*1 | 4 / 2 \*2 | 3 / 3 | 2.2 / not run |
| Coding | 3/6 | 6/6 | 4/6 | 4/6 | 1/6 | 0/6 | 0/3 |
| Bug fixing | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 2/2 | 0/1 |
| Reasoning | 4/6 | 6/6 | 6/6 | 6/6 | 3/6 | 2/6 | 2/3 |
| Long-text tracking | 2/2 | 2/2 | 2/2 | 2/2 | 0/2 | 2/2 | 0.2/1 |
| Output speed (tokens/s) | 25–41 | 28–51 \*4 | about 11–16 | 45–48 | 11.5–14 | 60–77 | 56–85 |
| Daily report task | about 9 s | not measured | not measured | 9–12 s | about 20 s | about 3 s | about 3–4 s |
| Time per round | 14–16 min | 49–53 min | 48–51 min | 55–57 min \*1 | 153–173 min | 58–64 min | about 22 min |

- Thinking levels are not uniform. Mistral has no medium level, so high was used. The speed and daily report figures for qwen4 were also measured at high.
- The output limit was generally 24,000 tokens per response, and 48,000 for qwen4 and Glimmer (high).
- \*1 Mistral first scored 7 / 5, and all 4 failures were cut off at the limit. Rerun with a 48,000 limit, 2 passed and 2 were cut off again. The time per round is for the first run and excludes the reruns.
- \*2 For qwen3.8, 1 task timed out (2,600 s) and 3 were cut off at the 24,000 limit. They were not rerun with a higher limit.
- \*3 The sheet task took about 28,000 and 34,000 tokens in the two rounds, so it would have been cut off at a 24,000 limit.
- \*4 Calculated from total wall time on the hard tasks, unlike the other columns.
- Each task was run only twice, so a gap of 1–2 points is not clear evidence of a difference.

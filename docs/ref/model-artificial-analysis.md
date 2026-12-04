# Artificial Analysis の Claude の値（エージェントのモデル選び）

くれた人：iizuka ／ 2026-11-21（元は layerx-ai-agent-hackathon。「モデル選択のとき、artificial analysisの値を参考にして」「え、エフォートごとの値段じゃないの？」）。値は Claude の Haiku のサブエージェントが WebFetch で取った。要約を通しているので、ブラウザでは確かめていない。

出典：https://artificialanalysis.ai/providers/anthropic （1タスクの費用・指数）、https://artificialanalysis.ai/models/claude-opus-5-5 など各モデルのページ。ページの値は「過去5日の平均」で変わる。

effort ごとの Intelligence Index ／ 1タスクあたりの費用（USD、Cost per Task）

| モデル | low | medium | high | xhigh | max |
|---|---|---|---|---|---|
| Fable 5.2 | 54 ／ 3.10 | 56 ／ 3.80 | 62 ／ 9.08 | 62 ／ 14.83 | 65 ／ 26.54 |
| Opus 5.5 | 35 ／ 0.98 | 48 ／ 2.45 | 52 ／ 3.46 | 57 ／ 6.05 | 59 ／ 10.04 |
| Sonnet 5.5 | 26 ／ 0.51 | 31 ／ 0.78 | 42 ／ 1.64 | 50 ／ 4.09 | 55 ／ 10.02 |
| Haiku 5.5 | 19 ／ 0.044 | 25 ／ 0.092 | 30 ／ 0.16 | 35 ／ 0.25 | 36 ／ 0.41 |

- トークンあたりの値段は effort で変わらない。入力／出力（USD/100万トークン）：Fable $8／$40、Opus $4／$20、Sonnet $2／$10、Haiku $0.10／$0.50。effort で変わるのは使うトークンの数（Index を回した出力トークン：Opus low 21M → max 218M など）
- 出力の速さ（tokens/s）：Fable・Opus 約110、Sonnet 約140、Haiku 約230
- 最初の回答トークンまで（秒、推論の時間を含む）：high 10〜25、xhigh 30〜70、max は数分
- Cost to Run Intelligence Index と Coding・Agentic Index は、ページの本文に数値がなかった

使っているモデルの割り当ては [CLAUDE.md](../../CLAUDE.md) の「エージェントチーム」。

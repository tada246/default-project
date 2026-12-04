# tada246 の log

## 2026-12-04
- [#5](https://github.com/tada246/default-project/issues/5) Web ページの取得。元は tada246/default-mvp-project で MVP の流れを決めていたとき（[default-mvp-project#1](https://github.com/tada246/default-mvp-project/issues/1)）。本人「Firecrawlとか使えば、CSRもいけるの？」「Firecrawlホストできないの？軽いでしょ」→ 公式の self-host 手順を読んだ。API・ワーカー、Playwright、Redis、RabbitMQ、PostgreSQL の5つが要り、最低スペックは公式も出していない。ボット対策の Fire-engine とスクショは入っていない。AGPL-3.0。軽くないので捨てた。
- アプリ内ブラウザで足りると言ったら、本人「アプリ内ブラウザ制限ある？何十台もするんだよ。生のPlaywrightの方がいいか！」→ アプリ内ブラウザは1ペインで、初めてのサイトでは許可が出るので、数十台には向かない。Playwright で、ブラウザは1つ・タブを並列に開く形にした。本人「default-project に持ち帰って！」
- 部下が別々にスクリプトを呼ぶと、そのたびにブラウザが立つ。`serve` でブラウザを1つ立てておき、呼び出し側はそこにつなぐ形にした。同時に開くタブ数の上限は1回の呼び出しの中だけで、呼び出しをまたいだ上限はかけていない（迷ったので作らない）。
- 中身を取る方法。Mozilla Readability は jsdom が要って重いので捨て、main / article の一番長いものを本文にして turndown で Markdown にした。ボット対策を抜ける工夫（UA の偽装など）は入れない。
- ルートに package.json を置くと、テンプレートから作るアプリ自体の package.json とぶつかるので、`tools/fetch/` に閉じた。

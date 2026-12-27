# study-helper

Claude Codeとの対話で理解度を診断し、学習プランを作るためのリポジトリ。最初の題材は行列計算。

## 使い方

このフォルダをClaude Codeで開き、`/study-start` と入力する。診断を中断したときも、同じ入力で再開できる。

1. 聞き取り: 年齢、使える時間、目的
2. 診断: 項目ごとに理解の根拠がそろうまで質問
3. 学習プランと目標をHTMLで作成

複数のターゲットを並行して進められる。`/study-start` のあとに題材を書くと、そのターゲットから始まる(例: `/study-start 行列`)。

## 構成

- `.claude/skills/study-start/`: 診断とプラン作成の手順、題材、HTMLのひな形
- `docs/<題材>/plan.html`: 作成した学習プラン([公開ページ](https://ue-r.github.io/study-helper/))
- `private/`: 年齢、回答、学習の傾向の記録。GitHubには送られない

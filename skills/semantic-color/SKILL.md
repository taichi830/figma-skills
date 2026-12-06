---
name: semantic-color
description: Figma Variablesで色を選ぶ、追加する、命名するときに使う。既存トークンの再利用と、Semantic・Componentの使い分けを決める。
---

# Semantic Color

色は、見た目ではなく役割で管理する。同じ役割なら共有し、役割が違えば同じ色値でも分ける。

## 1. Layer：何を管理するか

| レイヤー | 管理するもの | 例 |
|---|---|---|
| Primitive | 色そのもの | `blue/600` |
| Semantic | コンポーネントをまたいで使う色の役割 | `background/action` |
| Component | 特定のコンポーネントだけで管理する色 | `pagingTab/background` |

Figmaでは、SemanticはPrimitiveを参照し、Componentは原則Semanticを参照する。レイヤーにはSemanticかComponentを適用する。

## 2. Usage：どの色を使うか

1. 同じ役割の色がすでにある → **既存のトークンを使う**。
2. 既存の色では表せない共通の役割がある → **Semanticを追加する**。
3. 特定のコンポーネントだけ色を独立して管理したい → **Componentを追加する**。

| シナリオ | トークンの例 |
|---|---|
| カードとページングタブに共通の控えめな背景色を使いたい | `background/neutral/subtle` |
| 選択中のタブを背景色で区別したい | `background/neutral/selected` |
| カードには影響させず、ページングタブ全体の背景だけ調整したい | `pagingTab/background` |
| 保存ボタンで操作を促したい | `background/action` |
| 保存に失敗したことを文字で伝えたい | `text/negative` |

ページングタブだからという理由だけで専用色は作らない。ほかと切り離して調整する必要が生じたときに作る。

## 3. Naming：どう名前を付けるか

Semanticは `type/role[/emphasis][/state]`。対象・役割・強調度・状態の順に並べる。強調度と状態は必要な場合だけ付け、`default` や `normal` で埋めない。

| 要素 | 選び方 |
|---|---|
| Type：何に使う？ | `background` 背景・塗り、`text` 文字、`icon` アイコン、`border` 枠線・区切り線、`overlay` スクリム・マスク |
| Role：何を伝える？ | `neutral` 通常、`brand` ブランド、`action` 操作の誘導、`accent` 情報の強調、`info` 案内、`positive` 成功、`negative` 失敗、`warning` 注意、`destructive` 損失を伴う操作、`inverse` 通常の明暗を反転した表現 |
| Emphasis：どの程度強調する？ | 文字・アイコンは `primary`（主情報）、`secondary`（補足）、`tertiary`（補助）。それ以外は `strong`（強め）、`subtle`（控えめ） |
| State：どんな状態？ | `pressed` 押下中、`disabled` 操作不可、`selected` 選択済み、`focused` フォーカス中 |

Typeは色を適用する対象。ボタンやカードの名前はSemanticに入れない。削除ボタンは `destructive`、削除の失敗は `negative`、削除前の注意は `warning` と、伝える意味で分ける。

例：本文は `text/neutral/primary`、補足説明は `text/neutral/secondary`、押下中の背景は `background/action/pressed`。

## 4. Mode：Light / Darkをどう扱うか

表示環境の違いはFigma VariablesのModeで管理する。トークンの名前と役割は変えず、Modeごとに参照先を切り替える。各Modeで、背景と文字・アイコンのコントラストを確認する。

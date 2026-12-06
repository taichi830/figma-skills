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
| Component | 特定のコンポーネントだけで独立して管理する色 | `pagingTab/background/neutral` |

SemanticはPrimitiveを参照する。Componentは、共通の役割へ追従させる場合はSemanticを、固有に管理する場合はPrimitiveを参照する。レイヤーにはSemanticかComponentを適用する。

ComponentがSemanticと常に同じ役割なら、Componentを増やさずSemanticを直接使う。Componentを作るのは、ほかの利用箇所から切り離して変更できることに意味がある場合だけにする。

## 2. Usage：どの色を使うか

1. 同じ役割の色がすでにある → **既存のSemanticまたはComponentを使う**。
2. 既存の色では表せない共通の役割がある → **Semanticを追加し、Primitiveを参照する**。
3. 特定のコンポーネントだけ色を独立して管理したい → **Componentを追加し、Primitiveを参照する**。
4. Component固有の名前を保ちつつ共通の役割へ追従させたい → **ComponentからSemanticを参照する**。ただし、独立した変更可能性が不要ならSemanticを直接使う。

| シナリオ | トークンの例 |
|---|---|
| カードとページングタブに共通の補足領域の背景色を使いたい | `background/neutral/secondary` |
| 選択中のタブを背景色で区別したい | `background/neutral/selected` |
| カードには影響させず、ページングタブ全体の背景だけ調整したい | `pagingTab/background/neutral` |
| 保存ボタンで操作を促したい | `background/action` |
| 保存に失敗したことを文字で伝えたい | `text/negative` |

ページングタブだからという理由だけで専用色は作らない。ほかと切り離して調整する必要が生じたときに作る。

同じ色値という理由だけで、役割の違うSemanticを参照しない。たとえばタブの選択背景を文字用のSemanticへ接続せず、独立管理ならComponentからPrimitiveを、共通の背景役割なら適切な`background/*`を参照する。

## 3. Naming：どう名前を付けるか

Semanticは `type/role[/hierarchy][/state]`。対象・役割・情報階層・状態の順に並べる。階層と状態は必要な場合だけ付け、`default` や `normal` で埋めない。

Componentは `component[/part]/type/role[/hierarchy][/state]`。先頭にコンポーネント名と、必要なら部位を置き、その後はSemanticと同じ語彙・順序を使う。コンポーネント名や部位はType・Roleの代わりにしない。

| 要素 | 選び方 |
|---|---|
| Type：何に使う？ | `background` 背景・塗り、`text` 文字、`icon` アイコン、`border` 枠線・区切り線、`overlay` スクリム・マスク、`shadow` 影の色 |
| Role：なぜこの色にする？ | `neutral` 特別な意味を持たない通常表示、`brand` ブランドらしさ、`action` 操作の誘導、`accent` 状態や操作を伴わない注目、`info` 情報・案内、`positive` 成功・完了、`negative` エラー・失敗、`warning` 問題が起きる可能性への注意、`destructive` 損失を伴う操作 |
| Hierarchy：情報の優先度は？ | `primary`（主情報）、`secondary`（補足）、`tertiary`（補助） |
| State：どんな状態？ | `disabled` 操作不可、`selected` 選択済み |

Hierarchyは、同じTypeとRoleの中で情報の優先度を区別するときに使う。たとえば本文や主要なアイコンは `primary`、説明文や補足領域は `secondary`、時刻などの付随情報は `tertiary`。部位や状態だけで用途が分かる場合は、階層を省略する。

Typeは色を適用する対象。ボタンやカードの名前はSemanticに入れない。削除ボタンは `destructive`、削除の失敗は `negative`、削除前の注意は `warning` と、伝える意味で分ける。

Roleは「ユーザーに何を理解・実行してほしいか」で選ぶ。次の順に判断する。

1. 損失を伴う操作 → `destructive`
2. 結果や状態を伝える → `positive`、`negative`、`warning`、`info`
3. 操作を促す → `action`
4. ブランドを示す → `brand`
5. 状態や操作を伴わず注目させる → `accent`
6. どれにも当てはまらない → `neutral`

`inverse`はRoleに使わない。明暗の反転は色の意味ではなく背景との組み合わせなので、ModeごとのPrimitiveの参照先でコントラストを確保する。たとえば選択中の背景は `background/neutral/selected`、その上の主情報の文字は `text/neutral/primary/selected` とする。

Semanticの例：本文は `text/neutral/primary`、補足説明は `text/neutral/secondary`、選択中の背景は `background/neutral/selected`。

Componentの例：選択中タブの背景は `tab/background/neutral/selected`、画像入力の追加アイコンは `pictureInput/add/icon/neutral/secondary`、ツールバーボタンの影は `toolbarButton/shadow/neutral`。

`button/primary/background`のように、variant名とTypeの順序が混ざる命名は避ける。操作を促すボタン背景なら `button/background/action` のように役割で表す。

## 4. Mode：Light / Darkをどう扱うか

表示環境の違いはFigma VariablesのModeで管理する。トークンの名前と役割は変えず、Modeごとに参照先を切り替える。各Modeで、背景と文字・アイコンのコントラストを確認する。

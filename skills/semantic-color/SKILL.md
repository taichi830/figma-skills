---
name: semantic-color
description: iOSアプリのSemantic Colorを設計・追加・変更・実装・レビューするときに使用する。Figma Variablesとの対応、命名、レイヤー構成、再利用、状態、表示環境、例外および承認ルールを定める。
---

# Semantic Color

## 1. 基本原則

- シンプルさを最優先する。意味を損なわずに再利用できる場合は再利用する。
- 色の値ではなく、色が担う意味と役割で設計する。
- 将来の可能性だけを理由にトークン、語彙、レイヤーを追加しない。
- 異なる意味は同じ色値でも分離する。同じ意味は要件を満たす限り共有する。
- 以下の規則で解決できない場合は独自に規則を拡張せず、ユーザーに確認する。

## 2. レイヤーと依存関係

| レイヤー | 責務 | 参照先 |
|---|---|---|
| Primitive | 固定の色値。例: `blue/600` | 色値 |
| Semantic | コンポーネントに依存しない色の役割 | Primitive |
| Component | 特定コンポーネント固有の色要件 | 原則Semantic |
| UI | トークンの利用 | SemanticまたはComponent |

PrimitiveとSemanticを基本とし、Componentは実際に固有の色管理が必要な場合だけ導入する。共通コンポーネントであること自体は導入理由にならない。

Componentに適切なSemanticがなく、汎用的な意味もない場合に限りPrimitiveの直接参照を許可する。階層を満たすためだけのSemanticを作らない。下位レイヤーから上位レイヤーを参照しない。

iOSにPrimitiveを定義することは必須ではない。Figmaでの論理的な依存関係とiOSでの色値の格納方法を区別する。

## 3. Semanticの命名

形式: `category/role[/emphasis][/state]`

CategoryとRoleは必須。EmphasisとStateは必要な場合だけ指定し、中間の省略も許可する。`default`、`normal` などの穴埋めは使用しない。EmphasisとStateの語彙は重複させない。各軸を一語に結合しない（後述のonXxx派生を除く）。

例: `surface/action`、`surface/action/pressed`、`surface/action/strong/pressed`、`foreground/neutral/primary`。

### Category

| 語彙 | 定義 |
|---|---|
| foreground | テキストやアイコンなど、情報・記号を描画する色 |
| surface | 画面、カード、ボタンなどの領域を塗る色 |
| border | 境界線・区切り線を描く色 |
| overlay | スクリムやマスクなど、上に重ねる視覚効果の色 |

backgroundやseparatorは独立Categoryにしない。button、badge、card、画面名などをSemanticに含めない。textやiconのような描画対象の区別は、その種類全体に共通する独立した設計要件がある場合に限り検討する。現行Categoryにない語彙の追加には承認が必要。同じ役割を理由なく複数Categoryに重複定義しない。

### Role

| 語彙 | 定義 |
|---|---|
| neutral | 特別な意味を付与しない通常のUI |
| brand | ブランドアイデンティティの表現 |
| action | 実行可能な操作を色によって明示・誘導する |
| accent | ブランドや操作誘導とは異なる、情報の視覚的強調 |
| info | 注意を向けてほしい通知・案内・事実 |
| positive | 成功、正常、好ましい結果・評価 |
| negative | 失敗、異常、好ましくない結果・評価 |
| warning | 潜在的な問題、リスク、注意喚起 |
| destructive | 削除、リセット、破棄など損失を伴う操作 |
| inverse | neutralの明暗関係を反転した表現 |

Roleは色の目的で選ぶ。ブランド色を使うだけではbrandにならず、タップ可能なだけではactionにならない。通常の本文・補足説明はneutral、注意を向ける案内はinfo、視覚的な強調はaccent。数値の正負や増減だけでpositive/negativeを決めない。

損失を伴う操作はactionよりdestructiveを優先する。その操作の失敗表示はnegative、潜在的なリスクの注意喚起はwarning。通常のキャンセルは色の目的に応じneutralまたはaction。inverseは単なる白・黒の別名ではない。

success、error、danger、cautionなど既存Roleの同義語を追加しない。色相、画面名、コンポーネント名、Emphasis、StateをRoleにしない。

### 背景に依存するRole: onXxx

foregroundに限り、対応するsurfaceが存在し、その背景専用の前景色が必要な場合に `onAction` などを定義できる。Xxxは定義済みの基本Roleとする。既存foregroundで意味とコントラストを維持できるなら再利用する。

背景のEmphasisによって前景色を独立管理する必要がある場合だけ `onActionSubtle` などを許可する。例: `foreground/onActionStrong/secondary` のStrongは背景側、secondaryは前景側の強調度を表す。全surfaceに機械的にonXxxを生成しない。

### Emphasis

| Category | 許可語彙 | 意味 |
|---|---|---|
| foreground | primary / secondary / tertiary | 主情報 / 補足情報 / 優先度の低い補助情報 |
| surface, border, overlay | strong / subtle | 通常より視覚的に強い / 弱い |

必要な場合だけ付与する。Category間で語彙を流用しない。強調度を構造上の階層の代用にしない。base、elevated、recessedは現時点では定義しない。強調度を理由に必要なコントラストを犠牲にしない。

### State

| 語彙 | 定義 |
|---|---|
| pressed | 押下中 |
| disabled | 操作不可 |
| selected | 選択済み |
| focused | フォーカス中 |

通常状態は省略する。Stateは最大1つ。selectedPressedなどの複合Stateは禁止する。複数状態の優先順位・組み合わせはコンポーネントまたは共通スタイルで管理する。

複数コンポーネントに共通する状態色はSemantic、固有の状態色はComponentで管理する。共通の一時的な透明度変化やアニメーションは共通スタイルまたは実装で扱う。色が変化しない状態のトークンは作らない。場当たり的な色値・透明度の指定は禁止する。

## 4. トークンの追加・分離・統合

1. 既存トークンとその定義・用途を確認する。
2. 意味と要件が一致する既存Semanticがあれば再利用する。既存のComponentが適切ならそれも再利用する。
3. 意味が異なる場合は色値が同じでも分離する。色値が違うだけではSemanticを分離しない。
4. 共通の役割に実際の強調度・状態の違いが必要なら、既存語彙を用いてSemanticを追加する。
5. コンポーネント固有の要件ならComponentを検討する。汎用的な意味がある場合はSemanticを優先する。
6. 既存語彙・規則で表現できなければ承認を求める。新語彙の定義、既存語彙との差、適用範囲、必要性を示す。

例: actionとaccentが同じ青でも統合しない。Badgeだけ色を変える必要がある場合、色の意味自体が異なるならSemanticを分け、同じ意味でBadge固有の変更ならComponentで扱う。

## 5. 表示環境

- Primitiveは表示環境に依存しない固定値とする。
- Light/Darkなどの違いはSemanticのPrimitive参照先で吸収する。
- Componentは原則Semanticの切り替えを継承する。Primitiveを直接参照する例外ではComponent側で吸収する。
- UI側で表示環境によるカラー分岐を行わない。Semantic名にlight、dark、highContrastを含めない。
- 背景と前景の組み合わせでコントラストを確認する。具体的な合格基準やHigh Contrast対応の必須範囲は本スキルでは規定しない。

## 6. FigmaとiOS

Semantic・Componentの意味と命名の対応関係を維持する。PrimitiveはFigmaで管理し、iOSでの定義は任意。Swiftの言語仕様に合わせた表記変換は許可するが、独自語彙への置換は禁止する。

| Figma | Swiftでの表記例 |
|---|---|
| foreground/neutral/primary | AppColor.Foreground.neutralPrimary |
| surface/action/pressed | AppColor.Surface.actionPressed |
| foreground/onAction | AppColor.Foreground.onAction |

Asset Catalog、Swiftコード、コード生成などの実装方式はプロジェクトに委ねる。型安全なAPIを推奨するが必須ではない。上記Swift名は例であり、特定のAPI構造を強制しない。Component固有の命名形式は本スキルでは固定しないが、FigmaとiOSの対応を維持する。

## 7. 禁止事項と例外

UIでのPrimitive直接参照、固定色値のハードコード、独自の表示環境分岐は禁止する。Semanticへの画面名・コンポーネント名・色相の混入、同義語の追加、不要な中間トークン、全組み合わせの機械的生成、色値の一致だけによる統合も禁止する。

以下は限定的に許可する。

- OS標準UIにおけるシステムカラー。
- 透明色（`.clear`）。
- ユーザー指定や外部データに由来する動的カラー。
- 共通スタイルで管理する押下などの透明度変化。
- 適切なSemanticがなく汎用的な意味もないComponentからのPrimitive参照。

例外を通常のSemantic管理の回避に利用しない。

## 8. エージェントの権限とレビュー

既存ルールの範囲内での再利用、必要なトークンの追加、導入条件を満たすComponentの追加は承認不要。

以下は事前にユーザーの承認を得る: 新しいCategory・Role・Emphasis・State、既存トークンの意味変更・削除・統合、命名規則や設計ルールの変更、未定義の例外。承認された語彙・規則の変更はスキルに反映する。

レビューでは、既存トークンの再利用、意味の整合性、命名語彙、レイヤー依存、追加の必要性、表示環境、Figma/iOSの対応、例外の妥当性を確認する。違反があれば該当規則と修正案を示す。未確認の既存トークンやFigmaとの対応を推測で断定しない。

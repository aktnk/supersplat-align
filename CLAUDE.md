# CLAUDE.md — supersplat-align

SuperSplat Editor（PlayCanvas, v3.10.x）をベースに、**複数の3DGSデータ（季節違いなど）の位置合わせ（アライン）機能**を追加するフォーク。

## ゴール

複数の3DGSデータに対して、次の3つを一致させた状態で **PLY保存** できること。

1. スケール
2. 原点（0, 0, 0）
3. 方向（水平・向き）

### スコープ外（後回し・手を出さない）

- splat-tour への組み込み
- UIの細かい磨き込み（見た目・文言・レイアウト調整）
- 3DGSのノイズ除去機能（作らない。代替として「近傍スナップ」「退化警告」を入れる）

## 開発の大前提：既存機能の最大限の活用

新規実装より先に、必ず既存の仕組みで実現できないかを確認する。下表は流用元の目安。

| 必要な機能 | 流用する既存実装 |
|---|---|
| 2点ピック＋実寸指定によるスケール | `src/tools/measure-tool.ts`（2点計測・長さ入力で `EntityTransformOp` によるスケール） |
| 地面3点による水平化 | `src/tools/orient-tool.ts`（3点→平面法線→グリッド平面へ回転、軸スナップ付き） |
| 画面座標→ワールド座標のピック | `src/picker.ts`（`readDepth` / `readDepths`）、各ツールのクリック処理 |
| 変換の適用・Undo/Redo | `src/edit-ops.ts` の `EntityTransformOp` / `MultiOp`、`edit.add` → `src/edit-history.ts` |
| ピボット・ギズモによる微調整 | `src/pivot.ts`, `src/tools/move-tool.ts` / `rotate-tool.ts`, `src/entity-transform-handler.ts`, 変換パネル `src/ui/transform.ts` |
| シーン内の splat 取得・表示切替 | `events.invoke('scene.splats')`、`Splat.visible`（`src/splat.ts`） |
| キーボードショートカット | `src/shortcut-manager.ts`（定義）、`src/shortcuts.ts`（ディスパッチ） |
| ツール登録・切替 | `src/tools/tool-manager.ts`、`src/main.ts` |
| PLY書き出し | `src/file-handler.ts`（`scene.export`）、`src/splat-serialize.ts` |
| 画面上のポイント・線の描画 | `src/tool-overlay.ts`, `src/ui/dimension-labels.ts` |
| 文言 | `src/ui/localization.ts`（i18n キー。`npm run lint:locales` で検査） |

### 追加機能は専用フォルダに分けて実装する

上流（playcanvas/supersplat）の更新を取り込みやすく保つため、追加機能は既存ファイルに混ぜず専用フォルダに置く。

- **追加コードはすべて `src/align/` 配下に置く**（ツール・数学処理・UI・ショートカット処理を含む）。`src/tools/` などの既存フォルダに新規ファイルを足さない。
  - 例: `src/align/tools/`（ピック系ツール）、`src/align/math/`（フィット・退化判定・スナップ検索）、`src/align/ui/`（パネル等）、`src/align/index.ts`（登録の入口）
- **テストは `test/align/` に置く**。`package.json` の `test` スクリプトは対象ファイルを個別に列挙しているので、追加したテストをそこに足す。
- 既存ファイルへの変更は、`src/align/index.ts` の登録処理を呼び出すフック（`src/main.ts` での初期化、ツール登録、ショートカット定義、i18n キー追加など）に限定し、数行で済ませる。ロジックは既存ファイルに書かない。
- 既存ファイルを変更した箇所には `// align:` コメントを付け、上流マージ時に差分を追えるようにする。

## 用語

- **base**: 基準となる3DGS。座標系（スケール・原点・水平・向き）の基準を定義する。
- **target**: base に合わせ込む3DGS（季節違いなど）。

## アラインのワークフロー（毎回フル手順を通す前提）

ステップの省略・順序入れ替えは想定しない。各ステップは前ステップまでの変換を反映した状態から始まる。

1. **2点スケール** — 実寸が既知の2点をピックし、長さを入力してスケールを確定。
2. **地面3点水平** — 地面上の3点をピックし、その平面を水平（XZ平面、+Y上）に合わせる。
3. **原点 (0,0,0)** — 原点にしたい1点をピックし、その点が (0,0,0) になるよう平行移動。
4. **3点対応フィット** — base と target で対応する3点ペアをピックし、target を base に合わせ込む（target のみ）。
5. **微調整 ＆ Enter 確定** — 既存の移動/回転ギズモで微調整し、Enter で確定。

base は 1〜3 で基準座標系を定義し、target は 1〜5 をすべて通す。

## 設計上の必須要件

### b / t キーによる高速表示切り替え
- `b` = base のみ表示、`t` = target のみ表示。**再読込はせず `Splat.visible` の切替だけ**で即時に切り替える（PLYの再パースやGPUアップロードを伴わないこと）。
- **キー競合に注意**: `b` は既存の `tool.brushSelection`（`Shift+B` は `tool.sphereBrushSelection`）、`Ctrl+T` は `timelinePanel.toggle` に割当済み。アラインモード中のみ `b` / `t` を優先し、それ以外では既存の割当を維持する方針とする（`src/shortcut-manager.ts` で解決）。
- `Enter` は `src/shortcuts.ts` の `controlKeys` に含まれ、ボタン等にフォーカスがあると握りつぶされる。確定操作が確実に届くよう、フォーカスの扱いを確認すること。

### 途中状態はメモリ上、PLY書き出しは最後だけ
- 途中の変換は **splat の entity transform（位置・回転・スケール）としてメモリ上に保持** する。splat データ本体は書き換えない。
- ステップ毎の変換は `EntityTransformOp`（複数なら `MultiOp`）で `edit.add` し、Undo/Redo 可能にする。
- PLY書き出しは全ステップの確認・確定後にのみ行う。書き出し時は既存の `splat-serialize.ts` がエンティティのワールド変換を焼き込む（ロード時に適用している Z軸180° 補正の打ち消しも含む）ので、**独自の焼き込み処理は書かない**。
- 一時ファイルや中間PLYを書き出さない。

### 変換は累積した現在の空間を基準に計算する
- 各ステップのピック点は、**それまでの変換が適用済みの現在のワールド座標**で取得する。
- 新しい変換はデルタとして現在の変換に合成する（`new = delta × current`）。ステップ毎に元データ座標から計算し直さない。
- ピック点を保持して後のステップで使う場合は、間にどの変換が入ったかを意識し、必要なら現在の空間へ変換し直してから使う。
- 3点対応フィットはステップ1で決めたスケールを壊さないよう、**剛体変換（回転＋平行移動、スケールなし）** を基本とする。水平を保つため Y軸回り回転＋平行移動に制約する選択肢も検討する。フィット後は残差（RMS）を表示する。

### ノイズ対策は「スナップ」と「退化警告」のみ
- **近傍スプラットへのスナップ**: ピックした位置（深度ピック）から一定半径内で最も近いスプラット中心に吸着させる。浮遊ノイズや半透明面でのピックぶれを抑える目的。
- **3点近接・共線（退化）警告**: 3点ピック系（地面水平・3点対応フィット）で、点同士が近すぎる、または三角形の面積が小さすぎる（ほぼ共線）場合に警告し、確定させない／再ピックを促す。2点スケールでも2点が近すぎる場合は警告する。
- 閾値はシーンのバウンディングサイズに対する相対値で決め、定数として1か所にまとめる。

## コマンド

```bash
npm install
npm run develop     # 開発サーバー（watch + serve、http://localhost:3000）
npm run build       # 本番ビルド（rollup）
npm run lint        # ESLint
npm run fmt         # Prettier チェック（fmt:fix で整形）
npm run lint:locales  # i18n キー整合チェック（文言を追加したら実行）
npm test            # tsc + 単体テスト（test/*.mjs）
```

コミット前に `npm run lint`、`npm run fmt`、`npm test`、`npm run build` を通すこと。

## コーディング規約

- TypeScript。既存のスタイル（Prettier / `@playcanvas/eslint-config`）に従う。
- コンポーネント間の連携は `events`（`events.on` / `events.fire` / `events.function` / `events.invoke`）を使う。既存のイベント名の命名に合わせ、アライン関連は `align.*` 名前空間にする。
- ユーザーに見える文言は直書きせず i18n キー経由にする（UI磨き込みはスコープ外だが、キーは用意する）。
- 数学処理（フィット計算、退化判定、スナップ検索など）は UI から分離した純粋関数にし（`src/align/math/`）、`test/align/` にテストを書く。
- `playcanvas` の `Vec3` / `Mat4` / `Quat` を使う。ホットパスでは既存コードと同様にモジュールスコープの一時オブジェクトを再利用する。

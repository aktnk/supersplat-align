# supersplat-align

[SuperSplat Editor](https://github.com/playcanvas/supersplat)（v3.10.2）をフォークし、**複数の3DGSデータの位置合わせ（アライン）機能**を追加するプロジェクトです。

> **状態: 開発中** — アライン機能はまだ実装されていません。現時点の動作はフォーク元の SuperSplat Editor と同じです。

## フォークした目的

同じ場所を季節や時期を変えて撮影した3DGSデータは、スケール・原点・向きがデータごとにばらばらです。そのままでは重ねて比較したり、同じ座標系のデータとして並べて使ったりできません。

SuperSplat Editor には計測・水平合わせ・移動/回転ギズモ・PLY書き出しといった、位置合わせに必要な部品がすでに揃っています。これらを最大限に活用し、複数データを一つの座標系に揃える作業をブラウザ上で完結できるようにするためにフォークしました。

## ゴール

複数の3DGSデータ（季節違いなど）について、次の3つを一致させた状態で **PLY として保存** できること。

1. スケール
2. 原点（0, 0, 0）
3. 方向（水平・向き）

### スコープ外

- UI の細かい磨き込み
- 3DGS のノイズ除去（代わりに「近傍スプラットへのスナップ」と「3点の近接・共線の警告」でピックのぶれを抑えます）

## アラインの手順（予定）

基準にするデータを **base**、base に合わせ込むデータを **target** と呼びます。

1. **2点スケール** — 実寸のわかっている2点を選び、長さを入力してスケールを決める
2. **地面3点で水平** — 地面上の3点を選び、その面を水平にする
3. **原点** — 原点にしたい1点を選び、(0, 0, 0) に移動する
4. **3点対応フィット** — base と target で対応する3点を選び、target を base に合わせる
5. **微調整して確定** — 移動/回転ギズモで微調整し、Enter で確定する

base は 1〜3、target は 1〜5 を毎回すべて通します。作業中は `b` / `t` キーで base と target の表示をすぐに切り替えられるようにします。途中の変換はメモリ上だけで扱い、PLY の書き出しはすべて確定したあとに一度だけ行います。

## セットアップ

Node.js 20.19 以降が必要です。

```sh
git clone https://github.com/aktnk/supersplat-align.git
cd supersplat-align
npm install
npm run develop   # http://localhost:3000
```

## フォーク元との関係

- 追加機能は `src/align/` に分けて実装し、フォーク元のファイルへの変更は最小限にとどめます。フォーク元の更新を取り込みやすくするためです。
- フォーク元の更新は次のように取り込みます。

  ```sh
  git remote add upstream https://github.com/playcanvas/supersplat.git   # 初回のみ
  git fetch upstream
  git merge upstream/main
  ```

- 開発の方針や設計上の決まりは [CLAUDE.md](CLAUDE.md) にまとめています。

## ライセンス

フォーク元と同じ MIT ライセンスです（[LICENSE](LICENSE)）。Copyright (c) PlayCanvas Ltd.

---

<!-- 以下はフォーク元（playcanvas/supersplat v3.10.2）の README です。フォーク元の更新を取り込みやすくするため、手を加えずに残しています。 -->

以下はフォーク元 [playcanvas/supersplat](https://github.com/playcanvas/supersplat) の README（原文のまま）です。

# SuperSplat Editor

[![Github Release](https://img.shields.io/github/v/release/playcanvas/supersplat)](https://github.com/playcanvas/supersplat/releases)
[![License](https://img.shields.io/github/license/playcanvas/supersplat)](https://github.com/playcanvas/supersplat/blob/main/LICENSE)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat&logo=discord&logoColor=white&color=black)](https://discord.gg/T3pnhRTTAY)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=flat&logo=reddit&logoColor=white&color=black)](https://www.reddit.com/r/PlayCanvas)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white&color=black)](https://x.com/intent/follow?screen_name=playcanvas)

| [SuperSplat Editor](https://superspl.at/editor) | [User Guide](https://developer.playcanvas.com/user-manual/gaussian-splatting/editing/supersplat/) | [Blog](https://blog.playcanvas.com) | [Forum](https://forum.playcanvas.com) |

The SuperSplat Editor is a free and open source tool for inspecting, editing, optimizing and publishing 3D Gaussian Splats. It is built on web technologies and runs in the browser, so there's nothing to download or install.

A live version of this tool is available at: https://superspl.at/editor

![image](https://github.com/user-attachments/assets/b6cbb5cc-d3cc-4385-8c71-ab2807fd4fba)

To learn more about using SuperSplat, please refer to the [User Guide](https://developer.playcanvas.com/user-manual/gaussian-splatting/editing/supersplat/).

## Local Development

To initialize a local development environment for SuperSplat, ensure you have [Node.js](https://nodejs.org/) 20.19 or later installed. Follow these steps:

1. Clone the repository:

   ```sh
   git clone https://github.com/playcanvas/supersplat.git
   cd supersplat
   ```

2. Install dependencies:

   ```sh
   npm install
   ```

3. Build SuperSplat and start a local web server:

   ```sh
   npm run develop
   ```

4. Open a web browser tab and make sure network caching is disabled on the network tab and the other application caches are clear:

   - On Safari you can use `Cmd+Option+e` or Develop->Empty Caches.
5. Navigate to `http://localhost:3000`

When changes to the source are detected, SuperSplat is rebuilt automatically. Simply refresh your browser to see your changes.

## WebMCP

SuperSplat exposes native browser WebMCP tools for scene inspection, selection, editing, camera control, timeline and camera keyframe authoring, and import/export. See [WebMCP](docs/webmcp.md) for the tool contract, browser requirements and verification commands.

## Developing with AI

Coding agents: start from the [SuperSplat guides index](https://developer.playcanvas.com/user-manual/supersplat/llms.txt), which links a Markdown version of every page.

## Localizing the SuperSplat Editor

The currently supported languages are available here:

https://github.com/playcanvas/supersplat/tree/main/static/locales

### Adding a New Language

1. Add a new `<locale>.json` file in the `static/locales` directory.

2. Add the locale to the list here:

   https://github.com/playcanvas/supersplat/blob/main/src/ui/localization.ts

### Testing Translations

To test your translations:

1. Run the development server:

   ```sh
   npm run develop
   ```

2. Open your browser and navigate to:

   ```
   http://localhost:3000/?lng=<locale>
   ```

   Replace `<locale>` with your language code (e.g., `fr`, `de`, `es`).

## Contributors

SuperSplat is made possible by our amazing open source community:

<a href="https://github.com/playcanvas/supersplat/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=playcanvas/supersplat" />
</a>

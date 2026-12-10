# Big Fat Fish（大肥魚）3D Model

![大肥魚の 3D モデル（正面寄り・横・後ろ）](preview.png)

大肥魚のちびキャラの 3D モデルです。テクスチャ・リグ・アニメーション 7 種類が入った glTF（`.glb`）1 ファイルです。
ブラウザゲーム「大肥魚のプレゼント配り」で使っているモデルを、ほかのツールでも開けるよう、ゲーム用の圧縮をほどいて書き出しました。

A chibi 3D model of Big Fat Fish (大肥魚). One glTF binary with textures, a rig and 7 animations. It is the model from the browser game "Big Fat Fish's Present Delivery", exported without the game's mesh compression so that common tools can open it. [English summary below.](#english)

## ファイル

| ファイル | 内容 |
| --- | --- |
| `big-fat-fish.glb` | モデル本体（glTF 2.0 バイナリ） |
| `preview.png` | プレビュー画像（Blender の Workbench で描画） |
| `LICENSE` | ライセンスの全文（CC BY-NC-SA 4.0） |

## 仕様

| 項目 | 値 |
| --- | --- |
| 形式 | glTF 2.0（`.glb`）。必須の拡張なし |
| ポリゴン | 167,494 三角形・99,113 頂点（スキンメッシュ 1 つ） |
| マテリアル | 2 つ（`body`・`tail`）。ベースカラーのテクスチャだけ（4096×4096 と 1024×1024、JPEG） |
| ボーン | 120 本 |
| 大きさ | 高さ 1（足元が原点） |
| 向き | +Y が上、+X が正面 |
| 表情 | 表情のシェイプキー（ブレンドシェイプ）はありません。目は開いた形だけです |

Blender 5.1 の glTF インポーターで読み込めることを確かめています。

ゲームでのまばたき・輪郭線・トゥーン調の陰影は、ゲーム側のシェーダーで付けているので、このモデルには入っていません。

## アニメーション

| 名前 | 長さ | 内容 |
| --- | --- | --- |
| `idle` | 15.3 秒 | 待機 |
| `run_toddler` | 3.0 秒 | 小さな歩幅で、ちょこちょこ走る |
| `belly_slide` | 2.0 秒 | ペンギンのように、腹ばいで滑る |
| `victory_celebration` | 5.7 秒 | 喜ぶ |
| `hurt` | 13.8 秒 | 痛がる |
| `run` | 1.3 秒 | 走る |
| `jump` | 2.2 秒 | ジャンプ |

## クレジット

- キャラクター：大肥魚
- 元にしたイラスト（ちびキャラの三面図）：这个刀子真甜（[出典](https://xn--pssy23gqgbz2d718b.com/ja/works/deepseek202611140007.html)）
- 3D モデル化：kokushin
  - イラストから [Tripo AI](https://www.tripo3d.ai/)（Tripo Studio）で 3D モデルを作り、リグとモーションも Tripo AI で付けました。
  - その後、形とテクスチャを手直ししています（肌の色・白目など。画像生成 AI とスクリプトを使用）。

## ライセンス

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja)（表示 - 非営利 - 継承 4.0 国際）。全文は [LICENSE](LICENSE) にあります。

- **表示**：使うときは、上のクレジットとライセンスへのリンクを表示してください。モデルを変更したときは、そのことも書いてください。
- **非営利**：営利目的には使えません。
- **継承**：改変したものを配布するときは、同じ CC BY-NC-SA 4.0 で配布してください。

表示の例：

> Big Fat Fish 3D Model by kokushin, based on an illustration by 这个刀子真甜, licensed under CC BY-NC-SA 4.0

キャラクターと元のイラストの権利は、それぞれの作者にあります。

---

## English

A chibi 3D model of Big Fat Fish (大肥魚) as a single glTF 2.0 binary, `big-fat-fish.glb`, with no required extensions.

- **Mesh**: 167,494 triangles and 99,113 vertices in one skinned mesh.
- **Materials**: `body` and `tail`, base color textures only (4096² and 1024² JPEG).
- **Rig**: 120 bones.
- **Size and orientation**: 1 unit tall with the feet at the origin; +Y is up and +X is forward.
- **Expressions**: none (no blend shapes).
- **Animations**: `idle`, `run_toddler`, `belly_slide`, `victory_celebration`, `hurt`, `run`, `jump`.
- **Tested with**: Blender 5.1's glTF importer.

### Credits

- **Character**: Big Fat Fish (大肥魚).
- **Original illustration** (chibi turnaround): 这个刀子真甜 ([source](https://xn--pssy23gqgbz2d718b.com/ja/works/deepseek202611140007.html)).
- **3D model**: kokushin.
  - Generated from the illustration with [Tripo AI](https://www.tripo3d.ai/) (Tripo Studio), which also made the rig and the animations.
  - Then retouched in shape and texture (skin tone, whites of the eyes), using image-generation AI and scripts.

### License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution-NonCommercial-ShareAlike 4.0 International). The full text is in [LICENSE](LICENSE).

- **Attribution**: give the credits above and a link to the license, and say if you changed the model.
- **NonCommercial**: no commercial use.
- **ShareAlike**: if you distribute an adapted version, it must use the same license.

Example attribution:

> Big Fat Fish 3D Model by kokushin, based on an illustration by 这个刀子真甜, licensed under CC BY-NC-SA 4.0

The rights to the character and the original illustration belong to their respective authors.

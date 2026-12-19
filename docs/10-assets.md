# 10. 素材集（自作フォント・レイアウト）

ここにある素材はすべて自作で、**[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)**（パブリックドメイン相当）です。
自分のカスタムに自由に使ってください。純正ファームのデータや市販フォントは含んでいません。

## フォント

### dot5x7：ドットマトリクス

![dot5x7](img/font_dot5x7.png)

- 5×7 ドット。文字は `0-9 V W P S E T C . 空白`
- [`assets/fonts/dot5x7.json`](../assets/fonts/dot5x7.json)：行ごとの `"01110"` 形式
- [`assets/fonts/dot5x7.h`](../assets/fonts/dot5x7.h)：C 用。1 行 1 バイト（bit4 が左端）
- メイン画面では 1 ドットを 5 px（現在温度）や 1 px（右の列）で描いています

### seg7：7 セグメント数字

![seg7](img/font_seg7.png)

- 純正の数字フォントと同じセルサイズ（23×28 / 11×14 / 7×9）
- [`assets/fonts/seg7.json`](../assets/fonts/seg7.json)：ファームと同じ 1bpp 形式（行優先・MSB が左・1 行 ceil(w/8) バイト）を 16 進文字列で格納
- [5章](05-fonts.md) の方法で、純正の数字フォントと差し替えられます
- 形は式で描いているので、フォントファイルの権利は関係ありません

## レイアウト

160×40 の原寸 PNG は [`assets/layouts/`](../assets/layouts/) にあります。

### 採用したレイアウト

| | |
|---|---|
| ![](img/main_348.png) | ![](img/main_heating.png) |

- 背景 `#04F024`（RGB565 `0x0784`）
- 文字は白、1 px の黒い縁取り、その外側に 2 段階の暗い緑のハロー
- 右の列：P1（y=2）、設定温度（y=13）、V（y=23）、W（y=32）、x=134 から

### ドットマトリクスの案（検討段階のもの）

| | |
|---|---|
| **1** 赤 LED：P1 ＋ 設定温度、下段に V / W ![](img/concept_1.png) | **2** 設定温度を大きく、P1 と V / W は下段 ![](img/concept_2.png) |
| **3** SET ラベル付き ![](img/concept_3.png) | **4** ドットを詰めて太く ![](img/concept_4.png) |
| **5** アンバー ![](img/concept_5.png) | **6** グリーン ![](img/concept_6.png) |
| **7** ホワイト＋オレンジ ![](img/concept_7.png) | **8** 加熱中の例（286 → P2 320） ![](img/concept_8.png) |

## 起動アニメーション・音

- [`docs/img/boot_anim.gif`](img/boot_anim.gif)：160×40 を 4 倍に拡大、20 fps
- [`docs/img/boot_sound.wav`](img/boot_sound.wav)：ファームが実際に出すブザー音
- [`docs/img/boot_anim_sound.mp4`](img/boot_anim_sound.mp4)：映像と音を合わせたもの

公開用に、アニメの「はんだ付け開始」の文字は [BIZ UDゴシック](https://github.com/googlefonts/morisawa-biz-ud-gothic)（SIL OFL 1.1）で描いています。

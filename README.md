# T90A カスタム手引き（非公式）

ALIENTEK T90A はんだごての **起動画面アニメーション・起動音・メイン画面レイアウト・ボタン案内画面** を
自作コードで差し替えたときの手順と調べた内容をまとめたドキュメントです。

> [!WARNING]
> **非公式・自己責任です。** このリポジトリは ALIENTEK（正点原子）とは一切関係がありません。
> ファームウェアの改造は保証対象外になる可能性があり、最悪の場合は機器が起動しなくなります。
> 書いてある内容で何が起きても作者は責任を負えません。

## このリポジトリに **含まれないもの**

- 純正ファームウェア（`.atk` / `.bin`）やその一部・逆アセンブル全文
- 改造済みの書き込みデータ（`.atk`）
- 公式ツール（ATK_T90.exe）
- 市販フォントから生成したビットマップ

**手順・仕組み・アドレスの説明と、説明用の短いコード片だけ** を載せています。
純正ファームと公式ツールは各自 ALIENTEK の配布元から入手してください。

## 前提

| 項目 | 値 |
|---|---|
| 機種 | ALIENTEK T90A |
| ファームウェア | V217（fw 1.1.7） |
| 純正 `t90.atk` の MD5 | `9700ee9044c52ee3f98ea6c757bc6d8f` |

アドレスはすべてこのバージョンのものです。**MD5 が違うファームには当てはまりません。**

## 目次

1. [全体の流れ](docs/01-overview.md)
2. [`.atk` 形式とフラッシュ配置](docs/02-firmware-format.md)
3. [起動アニメーションのフック](docs/03-boot-animation-hook.md)
4. [ブザーで音楽を鳴らす](docs/04-buzzer.md)
5. [内蔵フォントの取り出しと差し替え](docs/05-fonts.md)
6. [メイン画面を自作レイアウトにする](docs/06-main-screen.md)
7. [「ボタンを押して」画面の差し替え](docs/07-button-screen.md)
8. [ツールチェーン・リンカ配置・エミュレータ検証](docs/08-toolchain-verification.md)
9. [安全対策と復旧方法](docs/09-safety-recovery.md)

付録: [アドレス早見表](docs/appendix-addresses.md)

## 触っていないもの

ヒーター制御・温度制御・電源ネゴシエーション（PD/QC）には **一切手を入れていません**。
差し替えたのは「画面に何を描くか」と「ブザーをどう鳴らすか」だけです。
制御系を改造するのは危険なのでおすすめしません。

---

## English summary

Unofficial notes on customizing the ALIENTEK T90A soldering iron (firmware V217): an animated boot screen
with a buzzer soundtrack, a redesigned main screen, and a new "press the button" screen. The code runs from
unused flash and hooks the firmware's UI handler table. **Not affiliated with ALIENTEK. Use at your own risk;
it may void your warranty.** No stock firmware, no flashable images and no tool binaries are included,
only documentation and short illustrative snippets. Heater and temperature control are untouched.

## License

文章: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。文中のコード片: MIT。
ALIENTEK / T90 は各権利者の商標です。

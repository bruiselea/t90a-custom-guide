# 4. ブザーで音楽を鳴らす

実際にファームが鳴らす音（エミュレータで TIM1 を記録して WAV 化したもの）: [boot_sound.wav](img/boot_sound.wav) ／ 映像付き: [boot_anim_sound.mp4](img/boot_anim_sound.mp4)

## ハードウェア

- **パッシブブザー** を TIM1（`0x40012C00`）の CH1/CH1N の PWM で鳴らしています
- 純正は「ピッ」と鳴らす関数 `0x0800E569(duty%)` を使っていて、周波数は固定です
- 周期は `SYSCLK / 2700`。SYSCLK は `0x200001E4`、計算済みの周期は `0x200000EC` に入っています

| レジスタ | オフセット | 用途 |
|---|---|---|
| CCMR1 | `0x18` | `0x70` = PWM モード 2（鳴る）/ `0x50` = 強制非アクティブ（無音） |
| CNT | `0x24` | カウンタ |
| ARR | `0x2C` | **周期 → 音程** |
| CCR1 | `0x34` | **デューティ → 音量（っぽいもの）** |

すべて 16 ビットでアクセスします。

## 音程を変える

```c
#define TIM1_REG(o) (*(volatile unsigned short *)(0x40012C00 + (o)))
static void tone(unsigned hz, unsigned duty_pct)
{
    unsigned sysclk = *(volatile unsigned *)0x200001E4;
    unsigned ar = sysclk / hz;
    TIM1_REG(0x2C) = ar;
    TIM1_REG(0x34) = ar * duty_pct / 100;
    TIM1_REG(0x18) = 0x70;      /* 鳴らす */
}
static void silence(void) { TIM1_REG(0x18) = 0x50; }
```

### 注意点

- **プリスケーラなしでは 16 ビットの ARR が上限** なので、64 MHz では **約 977 Hz より低い音は出せません**。
  音はすべて 1000 Hz 以上（だいたい C6 より上）で作りました。生成スクリプトで assert しておくと安心です。
- デューティを下げると音が小さく、かつ細くなります。10% 前後でも十分聞こえます。
- **ノイズ** は、tick ごとに周波数をランダムに変えると「ザーッ」っぽくなります（爆発音に使いました）。
- 50 ms 刻みでしか更新しないので、細かいアルペジオは 1 tick に 1 音です。チップチューン風になります。

## 必ず守ること

1. **アニメ終了時に音を止め、ARR を純正の周期（`0x200000EC` の値）に戻す**。
   戻さないと、以後のボタン音の音程が変わってしまいます。
2. **ユーザーがビープを無効にしていたら鳴らさない**。
   `(*(unsigned char **)0x20000030)[0x54] != 0` がビープ無効の設定です。

```c
void snd_hook(unsigned t)
{
    const unsigned char *cfg = *(const unsigned char **)0x20000030;
    if (cfg[0x54] == 0) snd_tick(t);   /* 楽譜テーブルの t 番目を鳴らす */
}
```

## 楽譜の作り方

Python で **tick ごとの（周波数, デューティ）表** を作り、C のヘッダに書き出しました。
同じ表から WAV ファイルも書き出せば、書き込む前に PC で聞いて確認できます。
エミュレータで TIM1 への書き込みを記録して WAV にすると、「実際にファームが出す音」も確認できます（[8章](08-toolchain-verification.md)）。

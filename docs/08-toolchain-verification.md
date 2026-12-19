# 8. ツールチェーン・リンカ配置・エミュレータ検証

## ビルド

```sh
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -mfloat-abi=soft -O2 \
  -ffreestanding -nostdlib -fno-builtin -ffunction-sections -fdata-sections \
  -T link.ld -Wl,--gc-sections -o hook.elf hook.c -lgcc
arm-none-eabi-objcopy -O binary -j .tail hook.elf tail.bin
arm-none-eabi-objcopy -O binary -j .logo hook.elf logo.bin
```

- **`.data` / `.bss` は使えません**。グローバル変数は `const` だけにします。
- 純正の関数は、関数ポインタにアドレス（Thumb なので +1）をキャストして呼びます。
- `-ffunction-sections` で関数ごとにセクションを分け、リンカで置き場所を振り分けます。

## リンカスクリプトの例

```ld
MEMORY {
  LOGO (rx) : ORIGIN = 0x0800600C, LENGTH = 12800
  TAIL (rx) : ORIGIN = 0x0801E8A0, LENGTH = 0x760
}
SECTIONS {
  .tail : { KEEP(*(.text.entry)) KEEP(*(.text.ms_hook))
            *(.text.ms_*) *(.rodata.ms_*) } > TAIL
  .logo : { KEEP(*(.text.s13_hook)) *(.text*) *(.rodata*) } > LOGO
  /DISCARD/ : { *(.data*) *(.bss*) *(.ARM.*) *(.comment) }
}
```

ビルドスクリプトでは、ELF のシンボルから各フックのアドレスを読み、
イメージ内のハンドラ表（`0x080173C8` など）を `addr | 1` に書き換えています。
書き換え前に「純正の値（例: `0x08014D35`）が入っているか」を確認すると、間違ったファームへのパッチを防げます。
`logo.bin` はロゴ領域に、`tail.bin` は純正イメージの終わりを 0xFF で埋めた後ろに置き、ペイロード長を 4 の倍数にそろえます。
（復号したイメージのオフセット 0x1000 = `0x08006000` に `ATKLOGO` という目印があり、画素は `0x0800600C` からです。）

## エミュレータで確認する（unicorn）

書き込む前に、**改造したイメージを丸ごと unicorn（Cortex-M）に載せて、フック関数を直接呼びます**。

1. フラッシュ `0x08000000` 以降にイメージ、RAM `0x20000000` を確保。ペリフェラル領域 `0x40000000` もメモリとして確保
2. SYSCLK・cfg ポインタ・表示する値・DMA フラグなどを RAM に用意する
3. 必要なら純正ハンドラを `bx lr` だけのスタブに差し替える
4. `ms_hook` などを呼んで、終わったらフレームバッファ `0x2000111C` を PNG にする
5. 起動アニメは tick を 0..N と回して、全フレームと TIM1 レジスタの変化を記録 → GIF と WAV にする

### 確認したこと

- 表示値をいろいろ変えたときの画面（3 桁・2 桁、℉、回転 1）
- **画面番号が別のときは何も描かない**
- DMA フラグが 0 のときは待つ
- ビープ無効のときは TIM1 に触らない
- アニメの終わりで無音になり、ARR が純正の値に戻る
- 1 回の呼び出しの命令数（50 ms の周期に収まるか見積もるため）

エミュレータは「描いた絵が正しいか」と「暴走しないか」を事前に確かめるためのものです。
LCD の DMA の競合のような **タイミングの問題は再現できない** ので、最後は実機で確認します。

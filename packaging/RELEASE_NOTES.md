## Gedackt 8′ の音色を改良しました

WINDモードで、木製の停管 **Gedackt 8′** がより柔らかく、基音の際立つ響きになりました。歌口を渡る空気の流れが大きく振れると、振幅の増え方が緩やかになるように物理モデルを改訂しました。出力へのEQやフィルターは追加していません。Prinzipal 8′ の発音モデルは従来どおりです。

- 全73鍵（MIDI 24〜96）で、Jankeの規則による切り上げ高さを基準（×1.00）に統一しました。v2.0.0で加えた鍵ごとの補正を外し、各管の栓の位置を再調整しました。
- **既存のプロジェクトをお使いの方へ**　同じ設定でもGedacktの音色や音量が変わる場合があります。更新後にミックスのバランスをご確認ください。

## Downloads / ダウンロード

| OS | Package | Formats |
|---|---|---|
| Windows x64 | `OkumuLab1-2.0.1-win64.zip` | VST3, standalone |
| macOS 10.15+ (Apple silicon / Intel) | `OkumuLab1-2.0.1-macOS.zip` | VST3, Audio Unit, standalone |
| Linux x86-64 (glibc 2.35+) | `OkumuLab1-2.0.1-linux-x86_64.tar.gz` | VST3, standalone |

展開後、各パッケージの `README.txt` に沿ってインストールしてください。
Extract the package and follow the instructions in `README.txt`.

## Changes in v2.0.1

The **Gedackt 8′** has a rounder tone in WIND mode. The model now slows the growth of disturbances as the air jet swings farther across the mouth. No output EQ or extra filtering is applied. The Prinzipal 8′ model is unchanged.

The Gedackt now follows Janke’s cut-up rule at ×1.00 across all 73 keys (MIDI 24–96). We removed the per-key adjustments introduced in 2.0.0 and retuned each stopper. Existing projects using the Gedackt may sound different at the same settings. Check the balance of your mix after updating.

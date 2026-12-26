# GifTableBerth 1.0

[配布ZIPをダウンロード](./GifTableBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**GIFの圧縮画像データを1バイトも再エンコードせず、重複するローカル色表を安全に削減するツール。**

GIFの各フレームに別のLocal Color Table (LCT) があっても、インデックスとRGB色の対応が一致していればGlobal Color Table (GCT) を共有できる場合があります。GifTableBerthは既存GCTの全色を固定し、互換なLCTのみ統合する最適な部分集合を厳密探索。現実のGIFデコーダが1つでも不一致なら候補を出しません。

## 試す

比較レビュー（配布ZIP内: `review.html`） で実測画像、色表、成立・保留を確認できます。

- reuse-disposals：透過・部分矩形・廃棄2/3を含む5フレーム。LCT3枚を除いて36B削減、実描画一致。
- sparse-large-local：256色LCTを2枚持つが4色だけ使用。未使用色を明示許可して1,536B削減、画像データ完全保持。
- weighted-conflicts：大きなLCT1枚より互換な2枚を統合する方がGCT拡張費用込みで小さい。
- decoder-boundary-hold：モデル上36B削減可能でもPillowが37画素差、ImageMagick/FFmpegは0画素差。元GIFと診断用 **withheld-model-strip.png** だけを収録し、候補GIFは出しません。

### 実行

Python 3.10+（コアは標準ライブラリ）。候補出力はインストール済みPillow、ImageMagick 7（magick）、FFmpeg/ffprobeが必要です。ネット・アカウント・API・追加料金不要。検証環境：Pillow 13.0.0、ImageMagick 7.1.1-43、FFmpeg/ffprobe 7.1.6。

    python3 gif_table.py examples/reuse-disposals/source.gif my-result
    python3 gif_table.py examples/sparse-large-local/source.gif my-discard --unused discard
    python3 gif_table.py examples/reuse-disposals/source.gif my-protected --protect 2

出力は新規フォルダ。PASS（終了0）だけcandidate.gif、report.json。HOLD（終了3）は報告のみ。既存出力拒否は終了2。元ファイルは変更しません。

既定の `--unused preserve` では除去対象LCTの未使用色も保護します。`--unused discard` は**未使用LCT色の消失を明示許可**する方針ですが、使用インデックスと有効な透明インデックスのRGBは常に保持。両方針とも元GCTの全エントリ・背景インデックスを保持します。 `--protect N` は1始まりの既存LCTフレームを統合禁止にします（繰返し可）。将来フレーム別色表を独立編集する意図があるなら指定してください。

## 仕組み・同値条件

GIF構造とLZWを読み取り、各フレームの使用インデックス・色表・透明指定を検証します。LZW再エンコードは一切しません。各LCTの保護インデックス→RGB集合と必要GCT容量を算出します。元GCTの全色を固定し、既存LZW最小コード幅を考慮した保守的容量下限（元LCTサイズを上限、2色特例あり）を課します。同じ制約・容量のフレームはまとめて選ぶ方が常に削減量を増やします。

互換な部分集合に対し目的関数を **除去LCT合計バイト − 新設/拡張GCTの追加バイト** とし、分岐限定で正確に最大化。GCT容量最小、除去フレーム番号列の辞書順で同点解を決定。新規の未指定スロットは黒。既存GCT拡張費用は単調なので、残りLCT重量の総和を現在の純削減量に加えた値が上界です。探索打切りや削減0はHOLD。

変更をGCT追加/拡張・表サイズ/ソートヒント、除去対象のLCTフラグ等だけに限定。出力を再解析し、圧縮最小コード幅・全LZWデータサブブロック（区切りと終端込み）・インデックス配列・フレーム順/矩形/インターレース・GCE（透明、遅延、廃棄）・コメント/ループ拡張の全バイト一致を検証します。既存GCTは出力GCTの完全な接頭辞。各描画操作で使うRGBと透明インデックスが等しく、同じ廃棄処理ならキャンバスは帰納的に等しくなります。

独立の論理合成器では不透明背景/透明背景の2方針で2巡ずつ比較。さらにPillow、ImageMagick、FFmpegの実デコーダごとに全画素RGBAを完全比較。Pillowが読む遅延/廃棄/ループ、ImageMagickが読む遅延/廃棄/矩形寸法、FFprobeが読むPTS・durationも一致必須。実デコーダが不一致なら候補なし。実描画は有限観測であり、全アプリ・ブラウザの実時間ループの保証ではありません。

元GIFにGCTがない場合は、新たに背景色が意味を持つため、最初が全面不透明画像、全フレーム廃棄1（保持）明示の場合だけ許可。背景とLCT色の実装差があることはdecoder-boundary-holdで確認しました。

## 制限

- 信頼できる単独GIF89a、16MiB以下、画面2048×2048以下かつ1,048,576画素以下、128フレーム以下、総画像8,000,000画素、全キャンバス×フレーム12,000,000画素以内。最大20制約群、探索2,200,000状態。範囲超過や不正データはHOLD。
- コメント・事前のNETSCAPE2.0/ANIMEXTS1.0ループ拡張・通常GCEのみ対応。プレーンテキスト、未知拡張、ユーザー入力フラグ、未対応廃棄、色表欠落、破損LZW、末尾余分データ等は保留。背景色解像度情報・画素アスペクト保持。GCT新設/拡張時はソートヒント解除。
- 最小GIF全体を求めるツールではありません。再圧縮、色量子化、インデックス再配列、フレーム矩形最適化を対象外とし、モデル最適解が実描画で失敗した場合は代替解を勝手に出しません。未使用色やLCT独立編集の意図があるときは保護指定を。全例は合成無音GIFのみ。

## 既存との差分・公式資料

Gifsicleは既にローカル色表削減・GIF最適化を行い、ImageMagickにも色表/フレーム最適化があります。本ツールはそれらを置き換えるのでなく、**既存圧縮画像バイトを絶対に変えない**用途で元GCT/指定LCTを保護、厳密な純バイト最適化と複数実デコーダでフェイルクローズします。既存製品より小さいとは主張しません。IndexAtlasBerthはPNGのインデックス再配列、PaletteIndexBerth/PaletteForkはフォント、CueDelayBerthはAPNG遅延調整で別処理です。

- [GIF89a specification (CompuServe)](https://www.w3.org/Graphics/GIF/spec-gif89a.txt)
- [Gifsicle manual](https://www.lcdf.org/gifsicle/man.html)・[機能](https://www.lcdf.org/gifsicle/)
- [ImageMagick: disposal/coalescing](https://usage.imagemagick.org/anim_basics/)

## 検証

    python3 -B test_gif_table.py

独立の具体GCT全列挙1,600ケース・193,169色表。LZWクリア/リテラル420ケース616,607画素、実Pillowエンコーダ150ケース455,325画素、辞書飽和・遅延クリア・KwKwK検証。18不正入力保留。12合成ファイル7 PASS・5 HOLD、27フレーム、3実デコーダ34,992 RGBA画素比較差0、1,758B削減。実デコーダ境界負例は37画素差を確認してHOLD、改変色負対照もモデルHOLD。詳細はverification.jsonと各report.json。PNGは実Pillow展開時点の比較で、ブラウザUI/アクセシビリティは未検証です。

MIT（この実装と合成例）。Graphics Interchange Formatの著作権とGIFサービスマークはCompuServe Incorporatedに帰属します。

# vision — 画面の画像を数値に変える

[yolo_detector.py](yolo_detector.py) の `get_state()` は Android の画面を撮影し、YOLO で敵・ボタン・カードなどを探します。結果を33組の座標、合計66個の数値にまとめたものが、PPO に渡す `obs` です。`update_cache=True` のときは `env.current_state` にもコピーを保存します。

| 読み取るもの | 処理と結果 |
|---|---|
| HP・NP ゲージの長さ | [bar_detector.py](bar_detector.py) の `measure_bar_fill()` が、ゲージのどこまで色が付いているかを測ります。結果は `fill_ratio` として画像と一緒に [BarDataset](../utils/bar_dataset.py) に渡します。 |
| 宝具カードの位置 | `get_state()` は [CardMixin](../control/card_mixin.py) の `is_np_clicked()` で、すでに押した位置かどうかを確かめます。 |
| NP のパーセント表示 | [ocr_reader.py](ocr_reader.py) の `read_servant_np()` は数字の部分を切り取り、拡大して白黒にした後、Tesseract で読みます。たとえば「120%」なら整数の `120` を返します。受け付ける範囲は 0～300 で、読めない場合は `None` です。 |

現在の `main.py` から始まる処理では、ゲージの長さを測ります。数字を読む `read_servant_np()` はこの流れでは呼ばれていません。`ocr_reader.py` にも同名の `measure_bar_fill()` があり、こちらは [state_builder.py](../environment/state_builder.py) から参照されています。[Tesseract のファイル構成](../tools/Tesseract-OCR/DOCS.md)

[全体の流れに戻る](../DOCS.md)

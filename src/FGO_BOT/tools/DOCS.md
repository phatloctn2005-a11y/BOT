# tools — 画面の文字を読むための道具

[Tesseract-OCR](Tesseract-OCR/DOCS.md) には、画像の中の文字を読むためのデータや、Windows 用の関連ファイルがあります。画像から文字を読み取る処理を OCR と呼びます。

この道具を使うコードは [vision/ocr_reader.py](../vision/ocr_reader.py) の `read_servant_np()` です。NP の「120%」のような表示を読み取ります。一方、通常の実行でゲージの長さを測る処理は [vision/bar_detector.py](../vision/bar_detector.py) にあります。

[全体の流れに戻る](../DOCS.md)

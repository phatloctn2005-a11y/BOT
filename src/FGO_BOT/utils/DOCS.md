# utils — ゲージの画像と測定結果を保存する

[fgo_env.py](../environment/fgo_env.py) は、起動時に [bar_dataset.py](bar_dataset.py) の `BarDataset` を作ります。[yolo_detector.py](../vision/yolo_detector.py) はゲージの長さを測った後、画面の画像と検出結果を `save()` に渡します。

保存先は `main.py` と同じ場所の `FGO_bar_dataset/<時刻>/` です。1回の記録には次のファイルが入ります。

- `full_frame.png` は、ゲージを見つけたときの画面全体です。
- ゲージごとの PNG は、画面から切り取った部分です。
- `metadata.json` には、画像名、切り取った範囲、検出の確かさ、ゲージの割合が入ります。

保存の間隔は5秒以上で、1つの `BarDataset` が保存する上限は100回です。ゲージが見つからない画面は保存を見送ります。PPO に渡す画面情報は、保存処理を呼んだ `get_state()` が作ります。

[全体の流れに戻る](../DOCS.md)

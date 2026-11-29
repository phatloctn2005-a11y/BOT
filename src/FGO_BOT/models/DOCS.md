# models — 画面認識と操作選択に使うモデル

[config.py](../config.py) は、自分と同じ場所にある `models/` を基準に、次の2つのモデルの場所を指定します。

| 保存されているファイル | 読み込む場所 | 用途 |
|---|---|---|
| `FGO-ver8_best.pt` | [fgo_env.py](../environment/fgo_env.py) の `YOLO(YOLO_PATH)` | 画面の中から敵やカードなどを探します。 |
| `fgo_ppo2_.zip` | [main.py](../main.py) の `PPO.load(PPO_PATH, env=env)` | 各操作の確率を求めます。設定では拡張子を省いた `fgo_ppo2_` が指定されています。 |

YOLO のファイル名は、設定では `FGO-ver8_Best.pt`、Git 上では `FGO-ver8_best.pt` です。大文字と小文字を区別する環境では、`B` と `b` の違いで読み込み先が一致しません。

[全体の流れに戻る](../DOCS.md)

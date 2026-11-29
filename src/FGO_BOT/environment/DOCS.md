# environment — 画面認識と操作をまとめる

[main.py](../main.py) は [fgo_env.py](fgo_env.py) の `fgoevn(android)` を呼んで `env` を作ります。このクラスは、機能を分けて書いた5つのクラス（ミックスイン）を継承します。どのメソッドからも同じ `self` を参照できるので、画面から読み取ったカードの位置を、そのまま操作にも使えます。

| クラス | 担当すること |
|---|---|
| [YOLODetectorMixin](../vision/yolo_detector.py) | `get_state()` で画面を読み、66個の数値を返します。 |
| [ValidActionMixin](../agent/action_mask/valid_action_mixin.py) | 今選べる操作の番号を返します。 |
| [CardMixin](../control/card_mixin.py) | カードの候補と、すでに押した宝具カードの位置を記録します。 |
| [ActionMixin](../control/action_mixin.py) | `execute_action()` で選んだ操作を実行します。 |
| [RewardMixin](../agent/reward_mixin.py) | 操作の結果から点数と終了フラグを求めます。 |

`reset()` はカードの記録などを消し、現在の画面を読んで `(obs, {})` を返します。`step(action)` は17種類の操作のうち指定されたものを実行し、`(次の観察, 点数, 終了フラグ, False, {})` を返します。

[state_builder.py](state_builder.py) にも観察を組み立てるコードがあります。現在の `fgoevn` は上表の `YOLODetectorMixin.get_state()` を使います。`state_builder.py` は同じ名前をファイル直下の関数として import していますが、実際の定義はクラスの中にあります。

[全体の流れに戻る](../DOCS.md)

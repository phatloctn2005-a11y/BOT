# control — BlueStacks に接続してカードを押す

1. **接続する。** [game_controller.py](game_controller.py) の `connect_game()` は「BlueStacks App Player」のウィンドウを探して 1280 × 720 に調整し、uiautomator2 で `emulator-5554` に接続します。[main.py](../main.py) が受け取る `android` は、画面撮影とタップの両方に使われます。
2. **カードを記録する。** [card_mixin.py](card_mixin.py) は複数の画面からカードの位置を集め、すでに押した宝具カードの位置を覚えます。この記録を [操作候補の判定](../agent/action_mask/DOCS.md) でも使います。
3. **選んだ場所を押す。** [action_mixin.py](action_mixin.py) の `execute_action(action, state)` は操作番号を受け取ります。ボタンを押すときは、画面内の相対座標をピクセルに直して `android.click()` を呼びます。宝具カードでは `select_np_card()` を使います。

実行後は、最初の点数と、どの種類のカードを押したかを表す6つのフラグを [env.step()](../environment/fgo_env.py) に返します。この結果が点数の計算に使われます。`__init__.py` は現在空です。

[全体の流れに戻る](../DOCS.md)

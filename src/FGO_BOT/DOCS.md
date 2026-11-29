# main.py から見る FGO ボットの動き

このボットは、BlueStacks のゲーム画面を読み取り、次に押すボタンやカードを選びます。[main.py](main.py) を読むときは、まず `obs`（画面から読み取った情報）、`action`（操作の番号）、`reward`（その操作に対する点数）の3つを追うと、処理の流れが分かります。

## 起動して画面を読むまで

1. [game_controller.py](control/game_controller.py) の `connect_game()` が BlueStacks に接続します。`main()` は接続先を [fgo_env.py](environment/fgo_env.py) の `fgoevn` に渡します。このとき作られる `env` が、画面の読み取りとゲームの操作をまとめて担当します。
2. `fgoevn` が画面認識用の YOLO を読み込み、`main()` が操作を選ぶための PPO を読み込みます。モデルの場所は [config.py](config.py) に書かれています。
3. `env.reset()` がカードの選択記録などを消し、最初の画面を読み取ります。起動時のコードでは2回呼び出し、2回目の `obs` を使います。

## 1回の操作の流れ

| 順番 | 呼び出す処理 | 何が起きるか |
|---|---|---|
| 1 | `env.update_card_tracking(obs)` | 画面にあるカードと、すでに選んだカードの記録を更新します。 |
| 2 | `env.get_valid_actions(obs)` | 今選べる操作の番号を集めます。候補が空なら、0.5秒待って画面を読み直します。 |
| 3 | 操作を選ぶ | 宝具カード（NP）を選べる場合は、番号 8、9、10 の順に調べて最初の候補を選びます。それ以外では `predict_valid_action()` が、候補の中から PPO の確率が最も高い操作を選びます。 |
| 4 | `env.step(action)` | ゲームを操作し、点数を計算して、次の画面を読み取ります。`main()` は新しい `obs` で次の操作に進みます。 |

終了フラグが立つと `reset()` を呼びます。全体の動作確認は約5分で終了し、途中で Ctrl+C でも止められます。末尾の学習・保存処理は複数行の文字列に入っているため、この実行で使うのは学習済みモデルです。

## 調べたいことから読む

| 調べたいこと | 開くフォルダー |
|---|---|
| 画面のどこに敵やカードがあるか、どう調べるのか | [vision](vision/DOCS.md) |
| 今押せるボタンをどう絞り、点数をどう決めるのか | [agent](agent/DOCS.md) |
| 選んだカードを実際にどう押すのか | [control](control/DOCS.md) |
| 上の機能が1つの `env` で使えるのはなぜか | [environment](environment/DOCS.md) |
| YOLO と PPO のファイルはどこにあるか | [models](models/DOCS.md) |
| HP・NP ゲージの画像はどこに保存されるか | [utils](utils/DOCS.md) |
| 画面の文字を読むためのファイルはどこにあるか | [tools](tools/DOCS.md) |

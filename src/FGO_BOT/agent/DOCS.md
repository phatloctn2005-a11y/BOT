# agent — 操作を選び、結果に点数を付ける

| ファイル | いつ、何に使うか |
|---|---|
| [action_mask/valid_action_mixin.py](action_mask/valid_action_mixin.py) | 操作の前に、今の画面で選べる番号を集めます。[カードの判定例](action_mask/DOCS.md) |
| [ppo_agent.py](ppo_agent.py) | [main.py](../main.py) が `predict_valid_action()` を呼ぶと、候補の中で PPO の確率が最も高い番号を返します。`inspect_policy()` は各操作の確率を表示する関数で、カードの状態を調べるときに環境から呼ばれます。 |
| [reward_mixin.py](reward_mixin.py) | 操作の後、[fgo_env.py](../environment/fgo_env.py) が `calculate_reward()` を呼びます。操作前の画面情報、操作番号、最初の点数、どのカードを押したかを受け取り、点数と終了フラグを返します。 |

似た名前の [action_mask.py](action_mask.py) にも操作を選ぶコードがあります。実際に環境が読み込むクラスは、フォルダー `action_mask/` の中にある `ValidActionMixin` です。[reward.py](reward.py) と `__init__.py` は現在空です。

[全体の流れに戻る](../DOCS.md)

# whale-eye-heartbeat

Mac が止まったことを、Mac の外から知らせるための見張りです。

- Mac は 1 時間ごとに `repository_dispatch`（type: `heartbeat`）を送ります。届くと「heartbeat」の回が 1 つできます。
- 「watch」が 30 分ごとに最後の heartbeat の回の時刻を読み、2 時間を超えて途絶えたら Slack に知らせます。戻ったらもう一度知らせます。
- 同じ途絶の知らせは最初の 1 回と、その後 6 時間ごとに 1 回までです。状態は回の成果物（artifact）に持ち、コミットはしません。
- 試す時は watch を手動で走らせ、`threshold_minutes` に短い値（例 1）を入れます。

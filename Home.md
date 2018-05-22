# APIの仕様

## POST /api/vote
各候補者に対して投票します。

各候補者を`candidate_<ID>`と表します。
`<ID>`の部分は各候補者固有のIDで、自然数にしてください。
1から始める必要はなく、重複がなければそれで大丈夫です。

`/api/vote`に対してPOSTリクエストを投げると投票ができます。

投票は各候補者に対して点数を指定する形で、結果はその点数を候補者ごとに合計する形で行います。
ランキング形式の場合、1位の人が最も大きい点数になるように調整してください。

#### コマンド 例）
```
$ curl -X POST -H 'Content-Type: application/json' -d '<JSON>' https://<voteapp domain>/api/vote
```

#### JSON 例）
```
{
  "candidate_1": 22,
  "candidate_4": 10,
  # ...
}
```

この場合、`candidate_1`に22点、`candidate_4`に10点、...を付ける投票になります。

#### 返り値 例）
```
{"status":"ok","id":<id>}
```

成功すれば、上のようなものが帰ってきます。
`<id>`は、投票に対して付与されたIDで、あまり気にする必要はないです。

## GET /api/result
`/api/vote`に投票した結果を合計して返します。

GETリクエストを投げる形で行い、JSON形式で各候補者の点数の総計が返ってきます。

#### コマンド 例）
```
$ curl https://<voteapp domain>/api/result
```
GETリクエストを投げるだけです。

#### 返り値 例）
```
{"candidate_2":86,"candidate_1":234}
```

こんな感じで、点数の合計が返ってきます。

## GET /api/clear
投票結果を全て削除します。元には戻りません。

特に認証もないです。GETリクエストを投げるだけです。

#### コマンド 例）
```
$ curl https://<voteapp domain>/api/clear
```

#### 返り値 例）
```
{"ok": "ok"}
```
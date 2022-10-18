## 概要

本ドキュメントではAPIスキーマを定義しています。

ただし設計段階のものなので、詳細は[Swagger UI](https://smartpointer.abelab.dev/swagger-ui/index.html)を参照してください。

## REST API

#### ヘルスチェックAPI

```
/api/health
GET
```

#### ルーム作成API

```
/api/rooms
POST
```

#### ルーム入室API

```
/api/rooms/{room_id}/join
POST
```

## STOMP（over WebSocket）

### Pub Topics

#### タイマー開始トピック

READY状態のタイマーを再開する場合もvalueを送信してください。

このときの`value`は初期設定時間ではなく、残り時間になります。

```
/app/rooms/{room_id}/timer/start

{
  "value": number, // タイマー時間を秒単位で指定（例：15分なら900にする）
}
```

#### タイマー停止トピック

```
/app/rooms/{room_id}/timer/stop
```

#### タイマーリセットトピック

```
/app/rooms/{room_id}/timer/reset
```

### Sub Topics

#### ユーザリスト購読トピック

```
/topic/rooms/{room_id}/users
```

#### タイマー購読トピック

```
/topic/rooms/{room_id}/timer
```